# Model Card — Outcomes Attention Score Predictor
**Version:** v1.0.0  
**Repository:** `KargoGlobal/outcomes-attention`  
**Branch:** `jfortierkargo-patch-1`  
**Authors:** Justin Fortier  
**Last updated:** July 24, 2026

---

## Overview

A gradient-boosted tree model (**LightGBM** — see *Model Architecture* below) that predicts the **attention score** of a Kargo **direct-sold** (`WINNER = 'DFP'`) ad placement before serving. One model covers banner/native inventory; a separate model covers video inventory. Attention score is a composite metric combining exposure and engagement signals into a single value representing the quality of user attention a placement is likely to receive.

The intended use is real-time bid optimization: at auction time, score candidate placements and preferentially serve to those with higher predicted attention scores. Scoring happens at **placement × hour** grain at inference time; the model draws on historical priors (CTR priors, computed per domain/slot/format/etc.) as input features to make that prediction.

---

## Baseline Performance

Evaluated on a time-ordered holdout (last 15% of the training window by `TIME_ID_UTC`). All metrics are on **out-of-sample test data** — no data leakage.

| Media Type | Model | val R² | test R² | test RMSE |
|---|---|---|---|---|
| Banner/Native | LightGBM | 0.725 | **0.710** | 0.0557 |
| Banner/Native | CatBoost | 0.712 | 0.699 | 0.0568 |
| Video | LightGBM | 0.882 | **0.886** | 0.0385 |
| Video | CatBoost | 0.863 | 0.871 | 0.0408 |

> **Note:** the current v100 config (`model_config_v100.yaml`) sets `train_catboost: false` — **only LightGBM is trained and served in production for v100.** The CatBoost rows above reflect an earlier run where both were trained; they're kept here for reference, but CatBoost is not part of the current production pipeline. See *Model Architecture* and *Inference and Export* below.

**Expected production range:** 0.68–0.73 R² for banner/native, 0.86–0.90 R² for video. Performance may fluctuate slightly as inventory mix and seasonality shift.

Video is more predictable than banner/native because video start and completion signals are strong, consistent, and tightly coupled to placement quality. Banner/native engagement (click rates) is noisier and lower-volume.

---

## Training Data

**Source:** `KRAKEN.PROD.REPH_KRAKEN_TRAFFIC`  
**Date range:** `TIME_ID_UTC` 2026052000 – 2026060823 (May 20 – June 8, 2026) — configured via `model_config_v100.yaml`; production retrains daily, so this range is a snapshot of one run, not a fixed window. Comparable Kargo models (e.g. optimal bid pricing) use 1–7 days of historical training data; this has not yet been tested for the attention model (see *Planned Next Steps*).  
**Filter:** `WINNER = 'DFP'` (**direct-sold only** — this model covers direct-sold inventory, not programmatically-won inventory)  
**Sample:** up to 2,000,000 rows (`sample_limit` in config)  
**Grain:** `(TIME_ID_UTC, AD_TAG_KARGO_ID, AUCTION_TYPE)` — one row per hourly placement/auction-type combination  
**Media type split:** All media types loaded; filtered before training (`SSP_RESPONSE_TYPE != 'VIDEO'` for banner/native, `== 'VIDEO'` for video)

**Row counts after filtering:**
- Banner/native: ~1,572,749 rows
- Video: ~427,251 rows

---

## Target Variable

The attention score is a weighted composite of exposure and engagement signals. **There is no final min-max scaling or percentile clipping applied to the composite `attention_score` itself** — normalization happens at the component level, and differently for each media type, as described below. (Source: `attention/model_pipeline/model_pipeline.py`, `model_config_v100.yaml`.)

### Banner/Native

```
exposure_raw = (0.5 × clip_log1p(CREATIVE_IMPRESSION) + 0.5 × clip_log1p(AD_TAG_COMPLETE_VIEW))
             × (1 + 0.5 × clip_log1p(AD_TAG_VIEW_PREDICT_IN_CONFIRMED_502)
                  + 0.3 × clip_log1p(CREATIVE_IMPRESSION_INSIDE)
                  + 0.2 × clip_log1p(AD_TAG_VIEW))

exposure_score = percentile_rank(exposure_raw)

click_rate    = (CREATIVE_CLICK + 0.5) / (CREATIVE_IMPRESSION + 1.0)
complete_rate = (AD_TAG_COMPLETE_VIEW + 0.5) / (AD_TAG_VIEW + 1.0)
engagement_raw   = 0.75 × click_rate + 0.25 × complete_rate
engagement_score = percentile_rank(log1p(engagement_raw × 1000))

attention_score = 0.60 × exposure_score + 0.40 × engagement_score
```

`clip_log1p` clips each raw signal to the 1st/99th percentile, then applies `log1p`. Both `exposure_score` and `engagement_score` are **percentile ranks (0–1)**, not min-max scaled values.

* **Note:** The `baseline × (1 + boost)` structure means a high-volume placement only gets a high score if the quality signals are also strong. If boost is zero, the placement still gets its baseline score with no amplification; if boost is high, an already-strong baseline gets pushed even higher.
* **Note:** For banner/native, "complete" doesn't mean the user watched to completion like a video — it means the ad met a higher viewability threshold (e.g. 100% of pixels visible for ≥1 second, or 50% visible for 2+ continuous seconds).
* **Note:** Viewability appears in both `exposure_score` (a volume measure — how much high-quality exposure happened in absolute terms) and `engagement_score` (an efficiency measure — what fraction of views converted to complete views). This isn't double-counting because the two components ask structurally different questions.

### Video

```
exposure_score = weighted sum of log1p + min-max scaled:
    0.50 × CREATIVE_IMPRESSION
  + 0.25 × AD_TAG_COMPLETE_VIEW
  + 0.25 × AD_TAG_VIEW_PREDICT_IN_CONFIRMED_502

engagement_score = weighted sum of log1p + min-max scaled:
    0.20 × VIDEO_START
  + 0.80 × VIDEO_COMPLETE

attention_score = 0.40 × exposure_score + 0.60 × engagement_score
```

> **Important — video engagement uses counts, not rates.** Unlike banner/native's `click_rate`/`complete_rate` (true ratios), video's `engagement_score` is built from raw event **counts** (`VIDEO_START`, `VIDEO_COMPLETE`), log-transformed and min-max scaled — confirmed directly from `model_config_v100.yaml`'s `engagement_cols: [VIDEO_START, VIDEO_COMPLETE]`. This means video engagement is not fully decoupled from traffic volume the way banner/native's is. **We investigated switching to a rate-based formula and decided against it for v100** — see *Known Limitations* below for why, and *Planned Next Steps* for the recommended path forward.

Column definitions (source: Omni AI):

**CREATIVE_IMPRESSION:** A count of impressions where the creative (the actual ad unit) was successfully rendered and displayed to the user. This is the standard "served impression" metric.

**AD_TAG_COMPLETE_VIEW:** The number of times an ad tag was viewed to completion — the user remained on the page long enough for the ad to be considered fully in-view for its entire duration. For video, this typically aligns with 100% video completion.

**AD_TAG_VIEW_PREDICT_IN_CONFIRMED_502:** A predicted viewability signal tied to Kargo's "502" confirmation event — a modeled/predicted in-view count used for viewability estimation before IAS or MOAT measurement is available.

**CREATIVE_IMPRESSION_INSIDE:** Similar to `CREATIVE_IMPRESSION`, but specifically counts impressions where the creative rendered inside the viewport (on-screen).

**AD_TAG_VIEW:** A count of times the ad tag itself was viewed — the ad slot entered the user's viewport. Broader than `CREATIVE_IMPRESSION_INSIDE`; fires at the tag level rather than the creative level. Often used as the denominator for viewability rate calculations.

Key distinctions:
- **Ad Tag vs. Creative:** "Ad Tag" metrics fire at the slot/container level; "Creative" metrics fire when the actual ad content loads within that slot.
- **View vs. Impression:** A "View" implies the ad entered the viewport; an "Impression" confirms the creative rendered.
- **_INSIDE suffix:** the event occurred while the ad was within the visible screen area.
- **_PREDICT_IN:** a modeled/predicted signal rather than a directly measured one.

* Note: These definitions are inferred from Kargo's ad server naming conventions and semantic model context.

---

## Features

39 features in banner/native model, 38 in video. Key categories:

**Placement identity (highest importance)**
- `AD_SLOT` — raw placement ID (`AD_TAG_KARGO_ID`); high-cardinality categorical, handled natively by CatBoost/LightGBM
- `DOMAIN` — publisher domain; top-100 kept, remainder grouped as `OTHER`
- `CLUSTER_DOMAIN` — Kargo domain cluster; same truncation as DOMAIN
- `DOMAIN_GROUPED`, `CLUSTER_DOMAIN_GROUPED` — top 100 by frequency, everything else becomes "OTHER"

**Device and context**
- `DEVICE_TYPE`, `ORTB_DEVICE_TYPE`, `OS`, `OS_VERSION_MAJOR`, `BROWSER`
- `COUNTRY_CODE`, `REQUEST_TYPE`
- `BIDDING_STRATEGY_TYPE`, `FLOOR_FROM_PUB`
- `PUBLISHER_DEAL_ID`, `AD_FORMAT_ID`

**Video-specific**
- `VIDEO_CONTEXT`, `VIDEO_PLACEMENT_TYPE`, `VIDEO_PLAYBACK_METHOD`
- `VIDEO_PLAYER_HEIGHT`, `VIDEO_PLAYER_WIDTH`, `VIDEO_POSITION`

**Temporal**
- `HOUR_OF_DAY`, `hour`, `day_of_week`, `is_weekend`, `daypart`
- `hour_sin`, `hour_cos` (cyclical encoding)

**CTR priors** (merged from separate priors query)
- `CTR_PRIOR_AD_SLOT`, `CTR_PRIOR_DOMAIN_GROUPED`, `CTR_PRIOR_CLUSTER_DOMAIN_GROUPED`
- `CTR_PRIOR_AD_FORMAT_ID`, `CTR_PRIOR_DEVICE_TYPE`, `CTR_PRIOR_MEAN`
- Video also merges `VIDEO_START_RATE_PRIOR` / `VIDEO_COMPLETE_RATE_PRIOR` at `AD_SLOT` and `DOMAIN_GROUPED` grain
- Interaction terms (banner/native only): slot × format, slot × device, domain × device, domain × format, format × device

**Explicitly excluded** (used only to compute the target)
- `AD_TAG_COMPLETE_VIEW`, `AD_TAG_CLICK`, `AD_TAG_VIEW`, `AD_TAG_VIEW_PREDICT_IN`,
  `AD_TAG_VIEW_PREDICT_IN_CONFIRMED`, `AD_TAG_VIEW_PREDICT_IN_CONFIRMED_502`,
  `AD_TAG_VIEW_PREDICT_OUT`, `CREATIVE_CLICK`, `CREATIVE_IMPRESSION`,
  `CREATIVE_IMPRESSION_INSIDE`, `VIDEO_COMPLETE`, `VIDEO_START`

---

## Model Architecture

**LightGBM is the model trained and served for v100** (`train_catboost: false` in `model_config_v100.yaml`; MLflow tag `model_architecture: lightgbm_onnx`). CatBoost hyperparameters remain in the config and the training code path still supports it, but it is currently disabled.

**LightGBM** — categoricals encoded via OrdinalEncoder before training. Hyperparameters (from `model_config_v100.yaml`):
- `n_estimators`: 600, `learning_rate`: 0.05, `num_leaves`: 63, `max_depth`: 8, `min_child_samples`: 20

Grid search / tuning is config-driven (`training.tuning.run_tuning`) and currently disabled for v100 (`run_tuning: false`); the hyperparameters above are used directly.

*(CatBoost hyperparameters, for reference if re-enabled: `iterations`: 600, `learning_rate`: 0.05, `depth`: 8, `l2_leaf_reg`: 3.)*

---

## Train / Validation / Test Split

Time-ordered split — no random shuffling (`training.split_mode: time_ordered`, `train_ratio: 0.70`, `val_ratio: 0.15`, `test_ratio: 0.15`). This ensures the model is always evaluated on future data, matching the production use case where the model predicts placements it has never seen.

| Split | Proportion | Banner/Native rows |
|---|---|---|
| Train | 70% | ~1,100,924 |
| Validation | 15% | ~235,912 |
| Test | 15% | ~235,913 |

---

## Known Limitations and Risks

**Cold start for new placements** — `AD_SLOT` is the most predictive feature. A placement that has never appeared in training data will have no learned embedding and will be scored on domain/device/temporal signals only. Model accuracy is lower for new or rare placements.

**Seasonality drift** — The training window is May 20 – June 8, 2026 for this snapshot. Performance may degrade on traffic with significantly different seasonal patterns. Recommend retraining at least quarterly; note production is confirmed to retrain daily.

**Single-table grain limitation** — The model is trained at the `(TIME_ID_UTC, AD_SLOT, AUCTION_TYPE)` grain with aggregated counts. Individual impression-level variation within a placement-hour is not captured.

**CTR priors are static** — The priors files (`bannernative_priors_new.csv`, `video_priors_new.csv`) are precomputed snapshots. They should be refreshed with each model retraining cycle.

**Video engagement score is count-based, not rate-based** — Unlike banner/native, video's `engagement_score` doesn't isolate engagement quality from raw traffic volume (see *Target Variable* above). A rate-based alternative was tested (`VIDEO_START`/`CREATIVE_IMPRESSION` and `VIDEO_COMPLETE`/`VIDEO_START`, smoothed) and found to be **not a safe drop-in replacement**: at this training grain (placement × hour), essentially all rows are low-volume (in one diagnostic run, 100% of rows had `CREATIVE_IMPRESSION < 10` and `VIDEO_START < 10`), so a naive smoothed rate produces a discretized, spiky distribution dominated by small-integer ratios rather than a smooth engagement signal. The correlation between the rate-based and count-based versions of the final `attention_score` was only ~0.64 — a substantive change, not a refinement. **Decision: keep the count-based formula for v100.** See *Planned Next Steps* for the recommended path if this is revisited.

**No causal validation yet** — The model predicts attention score based on historical patterns. Whether serving to high-predicted-attention placements *causes* better brand outcomes has not yet been validated. A/B testing is planned.

---

## Data Leakage Audit

An earlier version of this model used a two-table join that introduced ~45× row duplication from a grain mismatch, inflating R² to ~0.89 for banner/native. This was identified and corrected. The current single-table approach produces honest R² of 0.71 for banner/native.

Additionally, all raw event counts used to compute the attention score target (`CREATIVE_IMPRESSION`, `AD_TAG_CLICK`, etc.) are explicitly excluded from the feature set to prevent target leakage.

---

## Inference and Export

**LightGBM only is exported to ONNX for v100** via `attention/common/onnx_export.py` — confirmed from `attention.py`'s `_write_artifact_bundle()`, which calls `export_lightgbm()` on `payload["results"]["lightgbm"]` and does not export a CatBoost artifact. (CatBoost is not currently trained for v100 in any case — see *Model Architecture*.)

- LightGBM: exported via `onnxmltools` with `OrdinalEncoder` for categorical features; encoder serialized alongside the `.onnx` file as `_encoders.pkl`
- Inference wrapper: `OnnxPredictor.load(onnx_path, encoder_path).predict(X)`
- Artifacts and a `serving_contract.json` are written per media type and uploaded to `s3://brain-kargo-com/{env}/outcomes-attention/{version}/model/{timestamp}/`

**Repo note:** `scripts/banner_native_attention.py` is a stale, non-functional auto-conversion of the banner/native notebook — it's missing the actual target-formula code and references undefined variables. `attention.py` does not import it; it is not part of the production pipeline. Recommend fixing, removing, or clearly marking it deprecated so it isn't mistaken for a working reference.

---

## Reproducing These Results

```bash
# Set credentials
export SNOWFLAKE_ACCOUNT=dkmalpe-kargo
export SNOWFLAKE_USER=<your-email>
export MLFLOW_ALLOW_FILE_STORE=true

# Banner/native
python -m attention.attention \
  --version v100 \
  --env prod \
  --media-type banner_native \
  --experiment outcomes-attention-v100

# Video
python -m attention.attention \
  --version v100 \
  --env prod \
  --media-type video \
  --experiment outcomes-attention-v100

# View results
mlflow ui --backend-store-uri sqlite:///mlruns.db
# → http://127.0.0.1:5000
```

Full run takes approximately 2 hours per media type on a laptop (grid search over 8 hyperparameter combinations × 1.1M training rows) — note grid search (`tuning.run_tuning`) is currently disabled for v100; see *Model Architecture*.

---

## Planned Next Steps

- [ ] A/B test: 5% of traffic on a live client campaign optimized to predicted attention score vs. standard delivery; measure brand lift, consideration lift, purchase intent lift
- [ ] Rolling window retraining: replace hardcoded date range with `look_back_days` config + `--reference-date` CLI flag (production confirmed to retrain daily; test whether a shorter training window, e.g. 1–7 days as used by other Kargo models, holds up for this model too)
- [ ] Register best model in MLflow Model Registry for versioned production serving
- [ ] Refresh CTR priors on each retraining cycle
- [ ] Power analysis for A/B test sample size requirements
- [ ] **Video engagement score:** revisit rate-based formulation as a post-launch (not v100) project. The naive rate approach tested was not viable due to near-universal low-volume rows at placement×hour grain. Recommended direction: shrink each row's raw rate toward its corresponding `VIDEO_START_RATE_PRIOR` / `VIDEO_COMPLETE_RATE_PRIOR` (already computed elsewhere in this pipeline) rather than flat Laplace smoothing, then re-run the full structural, model-performance, and external Upwave-lift validation before adopting.
- [ ] Fix or remove `scripts/banner_native_attention.py` (see *Inference and Export*)


## APPENDIX:   Definition of every feature:


### Placement Identity

| Column | Definition |
|---|---|
| **AD\_SLOT** | The raw Kargo placement identifier (`AD_TAG_KARGO_ID`). Uniquely identifies a specific ad slot on a publisher page — the container where an ad renders. High-cardinality; each publisher property can have many slots. |
| **DOMAIN** | The publisher's website domain (e.g., `cnn.com`). Captures site-level context for the ad request. Top-100 by frequency retained; long tail collapsed to `OTHER`. |
| **CLUSTER\_DOMAIN** | A Kargo-assigned domain cluster grouping similar domains together (e.g., by content category, audience, or traffic pattern). Reduces cardinality while preserving signal beyond raw domain. |
| **DOMAIN\_GROUPED** | Same as `DOMAIN` but with the top-100 truncation explicitly applied as a feature column — everything outside top-100 is labeled `OTHER`. |
| **CLUSTER\_DOMAIN\_GROUPED** | Same truncation logic applied to `CLUSTER_DOMAIN`. |

---

### Device and Context

| Column | Definition |
|---|---|
| **DEVICE\_TYPE** | Kargo's internal device classification (e.g., Desktop, Mobile, Tablet). |
| **ORTB\_DEVICE\_TYPE** | OpenRTB standard device type integer (per IAB spec: 1=Mobile, 2=PC, 3=TV, etc.). May differ from Kargo's internal classification. |
| **OS** | Operating system of the user's device (e.g., iOS, Android, Windows). |
| **OS\_VERSION\_MAJOR** | Major version number of the OS (e.g., `17` for iOS 17). Captures version-level behavioral differences without full version cardinality. |
| **BROWSER** | The user's browser (e.g., Chrome, Safari, Firefox). Relevant for rendering behavior and cookie availability. |
| **COUNTRY\_CODE** | ISO country code of the user (e.g., `US`, `GB`). Geographic signal for CTR patterns. |
| **REQUEST\_TYPE** | How the ad request originated — e.g., direct tag, header bidding, programmatic. Affects auction dynamics and fill behavior. |
| **BIDDING\_STRATEGY\_TYPE** | The bidding strategy applied to the line item or deal (e.g., fixed CPM, dynamic/optimized). Influences which creatives compete and at what price. |
| **FLOOR\_FROM\_PUB** | The publisher-set price floor for the auction. Higher floors filter out lower-value bids and can correlate with premium inventory and CTR. |
| **PUBLISHER\_DEAL\_ID** | The deal ID associated with the publisher, if the request is part of a PMP or programmatic guaranteed deal. Null for open auction. |
| **AD\_FORMAT\_ID** | Kargo's internal identifier for the ad format (e.g., Breakout, Runway, Sidekick). Format is a strong CTR predictor given Kargo's format-driven creative strategy. |

---

### Video-Specific

| Column | Definition |
|---|---|
| **VIDEO\_CONTEXT** | The context in which the video ad appears — e.g., in-stream (pre/mid/post-roll) vs. out-stream (in-article, in-feed). Per OpenRTB spec. |
| **VIDEO\_PLACEMENT\_TYPE** | OpenRTB video placement type integer — describes where the player sits on the page (e.g., in-banner, in-article, interstitial). |
| **VIDEO\_PLAYBACK\_METHOD** | How the video starts playing — e.g., auto-play with sound, auto-play muted, click-to-play. Strong signal for engagement and completion likelihood. |
| **VIDEO\_PLAYER\_HEIGHT** | Height of the video player in pixels. Larger players generally correlate with higher viewability and engagement. |
| **VIDEO\_PLAYER\_WIDTH** | Width of the video player in pixels. Used alongside height to infer player size and aspect ratio. |
| **VIDEO\_POSITION** | Position of the video player on the page (e.g., above the fold, below the fold). Affects viewability and CTR. |

---

### Temporal

| Column | Definition |
|---|---|
| **HOUR\_OF\_DAY** | Raw hour of the ad request (0–23, UTC or local). |
| **hour** | Likely the same as `HOUR_OF_DAY` or a normalized/bucketed version used as a model feature. |
| **day\_of\_week** | Day of the week (0–6 or Mon–Sun). Captures weekly seasonality in user behavior. |
| **is\_weekend** | Binary flag: 1 if Saturday or Sunday, 0 otherwise. Simplifies the weekend vs. weekday CTR pattern. |
| **daypart** | Bucketed time-of-day segment (e.g., Morning, Afternoon, Evening, Late Night). Reduces `HOUR_OF_DAY` cardinality while preserving behavioral signal. |
| **hour\_sin / hour\_cos** | Cyclical sine/cosine encoding of the hour, so that hour 23 and hour 0 are treated as adjacent rather than maximally distant. Standard technique for circular time features. |

---

### CTR Priors

These are smoothed historical CTR estimates computed per dimension, merged in from a separate priors query. They encode past performance as a numeric feature, giving the model a strong baseline signal.

| Column | Definition |
|---|---|
| **CTR\_PRIOR\_AD\_SLOT** | Historical average CTR for this specific ad slot. Highest-resolution prior — captures slot-level creative and placement performance history. |
| **CTR\_PRIOR\_DOMAIN\_GROUPED** | Historical average CTR for the grouped domain. Site-level CTR baseline. |
| **CTR\_PRIOR\_CLUSTER\_DOMAIN\_GROUPED** | Historical average CTR for the domain cluster. Useful when a specific domain has sparse history. |
| **CTR\_PRIOR\_AD\_FORMAT\_ID** | Historical average CTR for the ad format. Captures format-level engagement patterns across all placements. |
| **CTR\_PRIOR\_DEVICE\_TYPE** | Historical average CTR by device type. Encodes the known CTR gap between mobile, desktop, and tablet. |
| **CTR\_PRIOR\_MEAN** | Global mean CTR across all traffic — used as the fallback/intercept prior when more specific priors are sparse or unavailable. |
| **VIDEO\_START\_RATE\_PRIOR / VIDEO\_COMPLETE\_RATE\_PRIOR** (video only, at `AD_SLOT` and `DOMAIN_GROUPED` grain) | Historical start/complete rates, used as input features. Not currently used in target construction — see *Known Limitations* re: video engagement score. |

---

### Interaction Terms

| Term | Definition |
|---|---|
| **slot × format** | Captures how a specific ad format performs on a specific slot — e.g., a Breakout unit on a particular CNN slot may have a very different CTR than the same format elsewhere. |
| **slot × device** | How a slot's CTR varies by device — e.g., a mobile-optimized slot may outperform on phone vs. desktop. |
| **domain × device** | Site-level CTR broken out by device — accounts for sites with very different mobile vs. desktop audiences. |
| **domain × format** | How a format performs on a given domain — some formats may be better suited to certain content environments. |
| **format × device** | Format-level CTR by device type — e.g., video formats may perform differently on mobile vs. desktop. |

---

### Explicitly Excluded (Target Leakage Prevention -- Used to Compute Attention_score)

| Column | Why Excluded |
|---|---|
| **AD\_TAG\_CLICK, CREATIVE\_CLICK** | Direct click counts — the numerator of CTR. |
| **AD\_TAG\_VIEW, AD\_TAG\_COMPLETE\_VIEW** | View/impression counts — the denominator of CTR. |
| **AD\_TAG\_VIEW\_PREDICT\_IN / \_CONFIRMED / \_CONFIRMED\_502 / \_PREDICT\_OUT** | Viewability signals derived from the same impression event. |
| **CREATIVE\_IMPRESSION, CREATIVE\_IMPRESSION\_INSIDE** | Creative-level impression counts — part of the target computation. |
| **VIDEO\_START, VIDEO\_COMPLETE** | Video engagement events that are outcomes of the same impression, not pre-request signals. |

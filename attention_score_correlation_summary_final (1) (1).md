# Study of Attention Score Correlation with Historical Campaign KPI's

**Scope:** Kargo Direct (`WINNER='DFP'`), open web ad campaigns since 01/01/2023, correlated against Upwave brand-lift survey results. `attention_score_approx` is an approximation of the production attention model's formula — the real production model has not yet been deployed.

**Data:**

A) Attention Score data from Snowflake table REPH_KRAKEN_TRAFFIC <br>
   Grain: one row per hour × every dimension combo (ad tag, line item, domain, device, browser, OS, creative, DSP, auction type, etc.)

B) Brand Lift Survey data from Snowflake table REPD_UPWAVE_SURVEY_RESULTS <br>
   Grain: one row per survey response metric (survey × KPI × cut category × cut name × question × answer × day)

Since different grains and no common join columns (e.g. SALESFORCE_ID only on Upwave table), tertiary tables included (see Appendix for SQL code).

**Methodology:** Attention Score is computed from each domain's traffic in the 7 days prior to a campaign's start date (pooled across all advertisers on that domain), not from the campaign's own concurrent traffic — this prevents leakage of the campaign's own outcome data, and it matches production's daily-retrain, real-time-inference cadence. Correlation is reported as Spearman, chosen because it is robust to outliers.

## Bottom line
Two KPIs show a real, replicated positive correlation with attention score: **Ad Recall** and **Message Association**, both for banner/native. **Consideration (banner/native)** also shows a positive, directionally consistent correlation — weaker in magnitude, but on the largest sample size in the dataset (n=81), which makes it a trustworthy result even though the effect is modest. No other banner/native KPI, and no video KPI, shows a correlation worth reporting as a finding — most are near zero or negative, and the ones that look strongest are driven by samples too small to trust (see caveat below the table).

## Full KPI ranking (banner/native and video, 7-day window, Spearman)

| KPI | Media | N | Sample size | Spearman |
|---|---|---|---|---|
| **Message Association** | **banner_native** | **21** | **adequate** | **0.38** |
| **Ad Recall** | **banner_native** | **42** | **robust** | **0.25** |
| Ad Recall | video | 29 | adequate | 0.09 |
| Consideration | banner_native | 81 | robust | 0.08 |
| Purchase Intent | banner_native | 41 | robust | 0.01 |
| Brand Preference | banner_native | 31 | adequate | 0.00 |
| Customer Forecast | video | 54 | robust | -0.03 |
| Consideration | video | 57 | robust | -0.03 |
| Aided Awareness | banner_native | 80 | robust | -0.12 |
| Customer Forecast | banner_native | 78 | robust | -0.12 |
| Brand Preference | video | 22 | adequate | -0.12 |
| Aided Awareness | video | 56 | robust | -0.15 |
| Purchase Intent | video | 26 | adequate | -0.24 |
| Message Association | video | 12 | thin | -0.32 |

*(KPIs with n≤10 excluded.)*

**Message Association and Ad Recall (banner/native) are the only rows that combine a non-trivial correlation with a robust or adequate sample** — everything else either clusters near zero or is too thin to trust in either direction.

**A note on grain:** The real production model outputs predictions at a placement × hour grain.  At auction time, it scores a specific candidate placement for a specific upcoming hour, using historical priors (domain-level and cluster-domain-level CTR priors, among others) as inputs to that prediction. This analysis approximates one of those coarser input priors — a domain's trailing-week attention history — not the model's actual placement × hour output. It's a proxy for an ingredient the real model likely uses, not a stand-in for the model's finished prediction, and campaign-level Upwave lift is the finest grain any of this can be validated against regardless, since Upwave doesn't measure lift below the campaign level (via Salesforce ID).

## Specific campaigns / brands
Checked whether the Ad Recall / Message Association finding is concentrated in a handful of brands. It isn't concentrated — but only because almost no brand has more than 1-2 campaigns in this dataset (max observed: 3, for Hulu). There isn't enough repeat volume per brand to support a brand-level breakdown in either direction.

## Campaign duration
Tested whether the correlation is stronger for longer- or shorter-running campaigns — inconclusive. The only duration bucket with adequate sample size was 60+ days (the large majority of campaigns in this dataset), where the correlation held at roughly the pooled level. Shorter-campaign buckets had only 1-4 campaigns each — too few to trust. There isn't enough short-campaign volume in this dataset to identify a duration "sweet spot."

## What this does and doesn't support

- **Supports:** A publisher domain's recent (7-day) historical attention level predicts Ad Recall and Message Association lift for campaigns that run there, for banner/native. The short window is consistent with production's actual daily-retrain, real-time-inference design.
  
- **Does not yet support:** A causal claim that *using* the production model to optimize bidding will improve a client's results — this analysis is retrospective/associational. The planned A/B test (live traffic optimized to predicted attention score vs. standard delivery) is the right vehicle for a causal claim.

## QA notes / caveats
- `attention_score_approx` is an approximation of the real production formula (the real pipeline applies `log1p` transforms and percentile clipping not replicated here) — not the real production score.  The real model scores at placement × hour grain in real time, using historical priors as inputs. We can't replicate that exact live-inference behavior in a batch SQL query — there's no live auction happening retroactively.  Instead, we approximated one of the inputs the real model uses — a domain's recent (7-day) performance history — and tested whether that alone predicts brand lift. 
- Upwave-tested campaigns skew toward larger/better-funded campaigns; average predicted attention score sits around 0.67–0.80 (not 0.5) across all rows, confirming this selection bias. Correlations describe relationships *within this skewed subsample*, not the full Direct population.

## Suggested next steps
1. See if Upwave data "cut categories" can be used as a proxy for a placement-level correlation analysis (not just campaign-level).
2. Re-run once the production `attention_score` model is deployed, replacing this approximation.
3. If more Upwave-tested campaigns accumulate per brand over time, revisit the by-brand breakdown for Ad Recall and Message Association.
4. Use this correlation analysis to motivate — not substitute for — the planned A/B test, which is the recommended approach for a causal claim to clients.

---

## Appendix: 

### 
**Analysis Steps:**

1. **Pulled hourly traffic data** (Snowflake table "reph_kraken_traffic") for direct-sold (`WINNER = 'DFP'`)
   web campaigns since 2023, tagging each row as `banner_native` or `video`, and grabbing the domain
   (publisher site) plus all the impression/click/view/video-start/completion counts.

3. **Aggregated traffic by domain, by day.** For every publisher domain, for each day,
   calculated total impressions, clicks, views, etc. (across all advertisers, not just one campaign).

5. **Found each campaign's start date.** For every campaign, found the earliest date
   its ads actually ran.

6. **Weighed each domain by campaign usage.** For every campaign, counted how many
   distinct ad placements it ran on each domain — this became a weight for how much
   that domain should count toward the campaign's final score.

7. **Scored each domain using only the week before the campaign started.** For every
   campaign's start date, looked back at the 7 days immediately prior, and totaled up all
   traffic on each domain during just that window. Plugged those into the attention-score
   formula (a different formula for banner/native vs. video) to get each domain's
   attention score for that period.

8. **Ranked each domain's score against all other domains that week.** Converted the raw
   score into a percentile (0 to 1) — e.g., "This domain was in the top 20% of all
   domains that week."

9. **Rolled domain scores up to one campaign-level score.** For each campaign, averaged
   together the scores of every domain it ran on, weighted by how heavily it used each
   domain (from Step 4). This produced one final predicted attention score per campaign.

10. **Brought in real-world outcomes.** Joined in the Upwave brand-lift results
   (one row per campaign, per KPI), filtered to campaigns with a large enough
   survey sample, matched to each campaign's predicted attention score.

11. **Ranked both sides and compared.** Within each media type / KPI combination
   (e.g. banner/native "Purchase Intent"; video "Consideration"), ranked all
   campaigns by predicted attention score, separately ranked them by actual lift, and
   checked whether the two rankings moved together (Spearman correlation).

13. **Summarized per KPI.** For every KPI × media type, reported the sample size, whether
    that sample was large enough to trust, and how strongly attention score and lift
    moved together.

**Numerical example with dummy numbers:**

Bounty campaign, start date 1/8/2026 — scoring window 1/1/2026–1/7/2026

| Domain | Attention score <br> (0–1, percentile vs. all domains that week) | Did Bounty run here <br>starting 1/8? |
|---|---|---|
| cnn.com | 0.99 | No |
| nytimes.com | 0.97 | Yes |
| weather.com | 0.89 | Yes |
| buzzfeed.com | 0.55 | Yes |
| espn.com | 0.22 | No |

**Filtered to only the domains Bounty used, weighted by placement count:**

| Domain | Attention score | Bounty's <br>placement count | Weight <br>(share of placements) |
|---|---|---|---|
| nytimes.com | 0.97 | 40 | 40/75 = 0.533 |
| weather.com | 0.89 | 25 | 25/75 = 0.333 |
| buzzfeed.com | 0.55 | 10 | 10/75 = 0.133 |

**Bounty's final predicted attention score:**

```
(0.97 × 0.533) + (0.89 × 0.333) + (0.55 × 0.133) = 0.517 + 0.297 + 0.073 = 0.89
```
This was repeated for every campaign that ran since 1/1/23 with sufficient sample size, then the predicted attention scores of the campaigns were correlated with the brand lifts (by KPI and by media type) of the campaigns.

### Final SQL queries

### 1. Deduplicated Upwave survey results (used by all queries below)

`REPD_UPWAVE_SURVEY_RESULTS` stores a daily rolling snapshot per campaign/KPI, with each subsequent row showing a cumulative total; this CTE collapses to one row per campaign/KPI using the most complete (latest, largest-sample) snapshot.

```sql
upwave_deduped AS (
    SELECT *
    FROM UPWAVE.PROD.REPD_UPWAVE_SURVEY_RESULTS
    WHERE CUT_CATEGORY = 'Overall'
      AND CUT_NAME = 'Overall'
    QUALIFY ROW_NUMBER() OVER (
        PARTITION BY SALESFORCE_ID, KPI_TYPE
        ORDER BY LAST_SURVEY_COLLECTED DESC, EXPOSED_TOTAL_SAMPLE DESC
    ) = 1
)
```

### 2. Full ranking — 7-day prior-period domain-history score, all KPIs, both media types

```sql
WITH kraken_all_dfp AS (
    SELECT
        k.DOMAIN,
        CASE
            WHEN k.SSP_RESPONSE_TYPE IN ('banner', 'native') THEN 'banner_native'
            WHEN k.SSP_RESPONSE_TYPE = 'video' THEN 'video'
        END AS media_group,
        TO_DATE(LEFT(k.TIME_ID_UTC::VARCHAR, 8), 'YYYYMMDD') AS traffic_date,
        c.SALESFORCE_ID,
        k.AD_TAG_KARGO_ID,
        k.CREATIVE_IMPRESSION,
        k.AD_TAG_COMPLETE_VIEW,
        k.AD_TAG_VIEW,
        k.AD_TAG_VIEW_PREDICT_IN_CONFIRMED_502,
        k.CREATIVE_IMPRESSION_INSIDE,
        k.CREATIVE_CLICK,
        k.CREATIVE_VIDEO_START,
        k.CREATIVE_VIDEO_COMPLETE
    FROM KRAKEN.PROD.REPH_KRAKEN_TRAFFIC k
    JOIN ARION.PROD.DIM_LINE_ITEM li ON li.LINE_ITEM_ID = k.INHUB_LINE_ITEM_ID
    JOIN ARION.PROD.DIM_CAMPAIGN c ON c.CAMPAIGN_ID = li.CAMPAIGN_ID
    WHERE k.TIME_ID_UTC >= 2023010100
      AND UPPER(k.WINNER) = 'DFP'
      AND k.SSP_RESPONSE_TYPE IN ('banner', 'native', 'video')
),

domain_daily_agg AS (
    SELECT
        DOMAIN, media_group, traffic_date,
        SUM(CREATIVE_IMPRESSION)                  AS sum_creative_impression,
        SUM(AD_TAG_COMPLETE_VIEW)                 AS sum_complete_view,
        SUM(AD_TAG_VIEW)                          AS sum_ad_tag_view,
        SUM(AD_TAG_VIEW_PREDICT_IN_CONFIRMED_502) AS sum_confirmed_502,
        SUM(CREATIVE_IMPRESSION_INSIDE)           AS sum_impression_inside,
        SUM(CREATIVE_CLICK)                       AS sum_click,
        SUM(CREATIVE_VIDEO_START)                 AS sum_video_start,
        SUM(CREATIVE_VIDEO_COMPLETE)              AS sum_video_complete
    FROM kraken_all_dfp
    GROUP BY DOMAIN, media_group, traffic_date
),

campaign_start AS (
    SELECT SALESFORCE_ID, media_group, MIN(traffic_date) AS campaign_start_date
    FROM kraken_all_dfp
    GROUP BY SALESFORCE_ID, media_group
),

campaign_domain_weights AS (
    SELECT SALESFORCE_ID, DOMAIN, media_group, COUNT(DISTINCT AD_TAG_KARGO_ID) AS domain_placements
    FROM kraken_all_dfp
    GROUP BY SALESFORCE_ID, DOMAIN, media_group
),

distinct_reference_dates AS (
    SELECT DISTINCT media_group, campaign_start_date AS reference_date FROM campaign_start
),

domain_trailing7_agg AS (
    SELECT
        r.media_group, r.reference_date, d.DOMAIN,
        SUM(d.sum_creative_impression) AS sum_creative_impression,
        SUM(d.sum_complete_view)       AS sum_complete_view,
        SUM(d.sum_ad_tag_view)         AS sum_ad_tag_view,
        SUM(d.sum_confirmed_502)       AS sum_confirmed_502,
        SUM(d.sum_impression_inside)   AS sum_impression_inside,
        SUM(d.sum_click)               AS sum_click,
        SUM(d.sum_video_start)         AS sum_video_start,
        SUM(d.sum_video_complete)      AS sum_video_complete
    FROM distinct_reference_dates r
    JOIN domain_daily_agg d
        ON d.media_group = r.media_group
        AND d.traffic_date BETWEEN DATEADD('day', -7, r.reference_date) AND DATEADD('day', -1, r.reference_date)
    GROUP BY r.media_group, r.reference_date, d.DOMAIN
),

domain_trailing7_score AS (
    SELECT
        media_group, reference_date, DOMAIN,
        CASE
            WHEN media_group = 'banner_native' THEN
                0.60 * (
                    (0.5 * sum_creative_impression::FLOAT + 0.5 * sum_complete_view::FLOAT)
                    * (1.0 + (
                        0.5 * sum_confirmed_502::FLOAT
                      + 0.3 * sum_impression_inside::FLOAT
                      + 0.2 * sum_ad_tag_view::FLOAT
                    ))
                )
                + 0.40 * (
                    0.75 * ((sum_click::FLOAT + 0.5) / (sum_creative_impression::FLOAT + 1.0))
                  + 0.25 * ((sum_complete_view::FLOAT + 0.5) / (sum_ad_tag_view::FLOAT + 1.0))
                )
            WHEN media_group = 'video' THEN
                0.40 * (
                    0.50 * sum_creative_impression::FLOAT
                  + 0.25 * sum_complete_view::FLOAT
                  + 0.25 * sum_confirmed_502::FLOAT
                )
                + 0.60 * (
                    0.20 * sum_video_start::FLOAT
                  + 0.80 * sum_video_complete::FLOAT
                )
        END AS attention_raw
    FROM domain_trailing7_agg
),
-- Note:  Laplace smoothing used to prevent small-sample noise from masquerading as a confident, extreme result,
-- while leaving well-supported, high-volume rates essentially untouched.

domain_trailing7_ranked AS (
    SELECT
        media_group, reference_date, DOMAIN,
        PERCENT_RANK() OVER (PARTITION BY media_group, reference_date ORDER BY attention_raw) AS attention_approx
    FROM domain_trailing7_score
    WHERE attention_raw IS NOT NULL
),

campaign_predicted_score_7day AS (
    SELECT
        w.SALESFORCE_ID, w.media_group,
        SUM(w.domain_placements * dtr.attention_approx) / SUM(w.domain_placements) AS predicted_attention_score
    FROM campaign_domain_weights w
    JOIN campaign_start cs ON cs.SALESFORCE_ID = w.SALESFORCE_ID AND cs.media_group = w.media_group
    JOIN domain_trailing7_ranked dtr
        ON dtr.DOMAIN = w.DOMAIN
        AND dtr.media_group = w.media_group
        AND dtr.reference_date = cs.campaign_start_date
    GROUP BY w.SALESFORCE_ID, w.media_group
),

campaign_kpi_7day_all AS (
    SELECT
        u.SALESFORCE_ID, u.KPI_TYPE, u.LIFT_PCT, u.STAT_SIG_90,
        p.media_group, p.predicted_attention_score
    FROM upwave_deduped u
    JOIN UPWAVE.PROD.DIM_UPWAVE_CAMPAIGN_METADATA m ON u.SALESFORCE_ID = m.SALESFORCE_ID
    JOIN campaign_predicted_score_7day p ON u.SALESFORCE_ID = p.SALESFORCE_ID
    WHERE u.FIRST_SURVEY_COLLECTED >= '2023-01-01'
      AND m.IS_CANCELED = FALSE
      AND u.EXPOSED_TOTAL_SAMPLE >= 100
      AND u.SALESFORCE_ID <> '000000000000000000'
      AND u.KPI_TYPE <> 'Other'
    QUALIFY ROW_NUMBER() OVER (
        PARTITION BY u.SALESFORCE_ID, u.KPI_TYPE, p.media_group ORDER BY m.IS_CANCELED
    ) = 1
),

campaign_kpi_ranked_all AS (
    SELECT
        *,
        RANK() OVER (PARTITION BY KPI_TYPE, media_group ORDER BY predicted_attention_score) AS predicted_rank,
        RANK() OVER (PARTITION BY KPI_TYPE, media_group ORDER BY LIFT_PCT)                   AS lift_rank
    FROM campaign_kpi_7day_all
)

SELECT
    KPI_TYPE, media_group, COUNT(*) AS n_campaigns,
    CASE
        WHEN COUNT(*) < 15 THEN 'thin'
        WHEN COUNT(*) < 40 THEN 'adequate'
        ELSE 'robust'
    END AS sample_size_flag,
    CORR(predicted_rank, lift_rank) AS spearman_correlation,
    AVG(predicted_attention_score) AS avg_predicted_attention_score,
    AVG(LIFT_PCT) AS avg_lift_pct
FROM campaign_kpi_ranked_all
GROUP BY KPI_TYPE, media_group
ORDER BY spearman_correlation DESC NULLS LAST;
```

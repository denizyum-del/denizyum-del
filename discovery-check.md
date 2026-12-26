# How to check API discovery after registration

A directory can accept a listing before a search tool returns it. This procedure separates what the directory acknowledged from what a user can find.

## Reference case

[AXELVIQ report, 30 November 2026](https://github.com/Merit-Systems/agentcash-skills/issues/56). The original registration used agentcash@0.17.1. The procedure below is a proposed follow-up. No new search results are claimed.

## Scope

Use only public search results and an existing registration receipt. This check requires no paid endpoint calls, wallet connection or new registration. Keep the tool version, locale and filters consistent across queries.

1. Copy the expected hostname from the listing. For the reference case, use `api.axelviq.com`. Record the original tool version separately from the version used today.
2. Run two searches in the same directory, first for `AXELVIQ`, then for `api.axelviq.com`. Record the UTC timestamp of each query.
3. Examine up to ten results in their displayed order. Compare the exact hostname, ignoring case. Count positions from one. A similar product name alone is insufficient.
4. Save one row per query in [observations.csv](observations.csv). Include a public evidence link when available. Exclude credentials, private URLs and user identifiers.
5. If the directory confirms a refresh time, repeat both queries after that time. Append rows so the earlier observations remain available.

## Interpretation

| Outcome | Record |
| --- | --- |
| Exact hostname found | MATCH and first matching position |
| Ten results inspected with no match | ABSENT_IN_SAMPLE and an empty position |
| Fewer than ten results available with no match | LIMITED_SAMPLE and the actual number inspected |
| Search failed or the hostname could not be verified | INCONCLUSIVE and the reason |

Absence in a sample cannot establish exclusion from an entire index. A later successful result cannot on its own explain the original failure.

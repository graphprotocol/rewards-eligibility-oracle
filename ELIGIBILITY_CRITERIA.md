# Indexing Rewards Eligibility Criteria

This document defines the requirements an Indexer must meet to be eligible for indexing rewards. It includes the current active criteria, a schedule of any upcoming changes, and a log of all historical requirements. The goal is to provide a transparent and predictable set of standards for all network participants.

---

## Upcoming Eligibility Criteria

**We will announce changes to the eligibility criteria in the table below.** Once the change goes live, it will be reflected in the [Active Eligibility Criteria](https://github.com/graphprotocol/rewards-eligibility-oracle/blob/main/ELIGIBILITY_CRITERIA.md#active-eligibility-criteria) section of this document.

| Upcoming Requirement | Justification | Date Requirement Will Be Updated/Introduced (YYYY-MM-DD) |
|----------------------|---------------|----------------------------------------------------------|
| **Subgraph Coverage, Stage 3:** The stake-scaled subgraph minimum will rise from 1 subgraph per 3M GRT to **1 subgraph per 2M GRT** of total stake (rounded up). To be active, an indexer must serve at least 1 qualifying query on each of at least **10 subgraphs**, or 1 subgraph per 2M GRT of total stake, whichever is greater. Only indexers with more than **20M GRT** of total stake will need more than 10 subgraphs. Indexers still need **5+ active days** in a given **28 day** period. From that date, each daily run checks every day still in the 28 day window against the indexer's new minimum, including days before 2027-01-19. See [How the Stake-Scaled Subgraph Minimum Works](#how-the-stake-scaled-subgraph-minimum-works) for how total stake is measured and for examples. | Indexing rewards depend on stake, so the indexers that receive the most rewards should do the most work. | 2027-01-19 |

> **Note**:
> We will typically allow a 14 day window after announcing a change before it goes live.

---

## Active Eligibility Criteria

The following criteria are used to identify indexers that should be eligible to receive indexing rewards.

- **Days Online Requirement:** Indexers must be active for **5+ days** in a given **28 day** period for rewards eligibility.
- **Daily Query Requirement:** To be active, an indexer must serve at least **1 qualifying query**.
- **Subgraph Coverage Requirement:** To be active, an indexer must serve at least 1 qualifying query on each of at least **10 subgraphs** that day, or **1 subgraph per 3M GRT** of total stake (rounded up), whichever is greater. Only indexers with more than **30M GRT** of total stake need more than 10. See [How the Stake-Scaled Subgraph Minimum Works](#how-the-stake-scaled-subgraph-minimum-works).
- **Query Quality Requirements:** A qualifying query is one that simultaneously meets **all** of the following criteria:
  - Query Response HTTP Status: **200 OK**.
  - Query Response Latency: **< 5,000 ms**.
  - Query Freshness: **< 50,000 blocks** behind chainhead.

Eligibility for indexing rewards is typically refreshed daily via the RewardsEligibilityOracle contract. Each daily run checks every day in the 28 day window against the criteria active on the day of the run, so a change to the criteria also applies to the earlier days still in that window.

> **Note**:
> Once an indexer has successfully qualified for indexing rewards by satisfying the active eligibility criteria, and a corresponding transaction has been submitted on chain by an authorized Oracle into the RewardsEligibilityOracle contract, the now eligible indexer can continue claiming indexing rewards from the protocol for the duration of the qualification period (default is 14 days), even if the active eligibility criteria change.

### Where These Criteria Are Enforced

The values above are the ones deployed today. Most are set in the deployment's `config.toml` (see [`config.toml.example`](./config.toml.example)): the analysis window under `[processing]` and the rest under `[eligibility_criteria]`. The query and the checks that apply them are in [`src/models/bigquery_provider.py`](./src/models/bigquery_provider.py), which also fixes the 2 values set in the query, and each indexer's stake is read from the chain by [`src/models/blockchain_client.py`](./src/models/blockchain_client.py) and turned into its required subgraph count by [`src/utils/subgraph_minimum.py`](./src/utils/subgraph_minimum.py).

| Requirement | Config Key | Deployed Value |
|-------------|------------|----------------|
| Days online required | `MIN_ONLINE_DAYS` | 5 |
| Analysis window (days) | `BIGQUERY_ANALYSIS_PERIOD_DAYS` | 28 |
| Qualifying queries per active day | None, set in the query | 1 |
| Subgraphs with a qualifying query per active day | `MIN_SUBGRAPHS` | 10 |
| GRT of total stake per required subgraph, when that comes to more than `MIN_SUBGRAPHS` | `GRT_PER_SUBGRAPH` | 3,000,000 |
| Delegation counted, as a multiple of the provision | None, read from the SubgraphService contract | 16 |
| Query response HTTP status | None, set in the query | 200 OK |
| Query latency must be below (ms) | `MAX_LATENCY_MS` | 5,000 |
| Blocks behind chainhead must be below | `MAX_BLOCKS_BEHIND` | 50,000 |

### How the Stake-Scaled Subgraph Minimum Works

The number of subgraphs an indexer must serve each day for that day to count as active is:

```text
required subgraphs = the greater of 10, or (total stake / 3M GRT) rounded up
```

In words, divide the indexer's total stake by 3M GRT and round up to a whole number of subgraphs. If the result is below 10, the minimum stays at 10. An indexer with exactly 30M GRT still needs 10 subgraphs, while one with 31M GRT needs 11.

Total stake is the GRT the indexer has provisioned to the SubgraphService plus the GRT delegated to that provision. Delegation counts only up to the SubgraphService's delegation ratio, currently 16 times the indexer's provision not counting any of it that is thawing, because delegation above that cannot be used for allocations and adds no rewards. For example, an indexer with 2M GRT provisioned counts at most 32M GRT of delegation, so its total stake is at most 34M GRT. GRT the indexer has staked but not provisioned to the SubgraphService does not count, and neither does GRT that is thawing (being withdrawn), whether from the provision or from delegation. The oracle reads each indexer's total stake once at every daily run and applies the resulting minimum to every day in the 28 day window, so a change in stake changes the minimum from the next run. The figure is what the HorizonStaking contract's `getTokensAvailable` returns for the indexer and the SubgraphService under that delegation ratio, so an indexer can check its own.

The count is of subgraphs the indexer **serves qualifying queries on**, not subgraphs it has synced. Not every synced subgraph receives queries every day, so plan sync capacity with headroom above your number.

This is Stage 2, which replaced Stage 1's rate of 1 subgraph per 4M GRT on 2026-12-08. The minimum will keep rising in stages towards a long-term target of **1 qualifying subgraph per 1M GRT** of total stake, keeping the minimum of 10. Stage 3, 1 subgraph per 2M GRT from 2027-01-19, is listed in the [Upcoming Eligibility Criteria](#upcoming-eligibility-criteria) table. Each stage after that will be announced there separately, with at least 14 days' notice and the data from the stage before it.

The examples below show the requirement at Stage 2, active since 2026-12-08, at Stage 3, from 2027-01-19, and at the long-term target, whose date is not yet set.

| Total stake | Stage 2, active since 2026-12-08 (1 per 3M GRT) | Stage 3, from 2027-01-19 (1 per 2M GRT) | Long-term target, reached in later stages (1 per 1M GRT) |
|-------------|-------------------------------------------------|-----------------------------------------|----------------------------------------------------------|
| 10M GRT | 10 / 3 = 3.33, rounded up to 4, so the minimum of 10 applies | 10 | 10 |
| 20M GRT | 20 / 3 = 6.67, rounded up to 7, so the minimum of 10 applies | 10 | 20 |
| 21M GRT | 21 / 3 = 7, so the minimum of 10 applies | 11 | 21 |
| 30M GRT | 30 / 3 = 10 | 15 | 30 |
| 31M GRT | 31 / 3 = 10.33, rounded up to 11 | 16 | 31 |
| 40M GRT | 40 / 3 = 13.33, rounded up to 14 | 20 | 40 |
| 50M GRT | 50 / 3 = 16.67, rounded up to 17 | 25 | 50 |
| 100M GRT | 100 / 3 = 33.33, rounded up to 34 | 50 | 100 |
| 200M GRT | 200 / 3 = 66.67, rounded up to 67 | 100 | 200 |

---

## Eligibility Requirements Changelog

This table tracks changes to the indexing rewards eligibility requirements over time.

| Requirement Category | Requirement Details | Effective Date (YYYY-MM-DD) | Change Type: Initial, Updated, New, Removed | Justification | Notes |
|----------------------|---------------------|-----------------------------|-------------|---------------|-------|
| **Indexer Activity** | Indexers must be active for **5+ days** in a given **28 day** period for indexing rewards eligibility. | 2026-08-25 | Initial | Encourages indexers to familiarize themselves with infrastructure maintenance and ongoing operations. | Planned for Rewards Eligibility Oracle launch |
| **Query Qualification** | Indexers must serve **≥1 qualifying query** in a day for the day to count towards the **Indexer Activity** requirement. | 2026-08-25 | Initial | Encourages indexers to become familiar with the process of syncing and serving subgraph data. | Planned for Rewards Eligibility Oracle launch |
| **Subgraph Coverage** | Indexers must serve qualifying queries on **≥1 subgraph** in a day for the day to count towards the **Indexer Activity** requirement. | 2026-08-25 | Initial | Sets a minimum number of subgraphs an indexer must serve each day. At **1** it is met by any day with a qualifying query. | Planned for Rewards Eligibility Oracle launch |
| **Query Response Quality** | *•* Query Response HTTP Status: **200 OK**<br>*•* Query Response Latency: **< 5,000 ms**<br>*•* Query Freshness: **< 50,000 blocks** behind chainhead. | 2026-08-25 | Initial | *•* Indexer infrastructure needs to serve successful queries to benefit data consumers.<br>*•* Fast query responses are important to data consumers.<br>*•* Encourages indexers to sync to chainhead. | Planned for Rewards Eligibility Oracle launch |
| **Subgraph Coverage** | Indexers must serve at least 1 qualifying query on each of **≥5 subgraphs** in a day for the day to count towards the **Indexer Activity** requirement. | 2026-10-06 | Updated | Encourages indexers to sync and reliably serve a range of subgraphs rather than a single one. | Raised from **1 subgraph**. Announced 2026-09-22 |
| **Subgraph Coverage** | Indexers must serve at least 1 qualifying query on each of **≥10 subgraphs** in a day for the day to count towards the **Indexer Activity** requirement. | 2026-10-27 | Updated | Encourages indexers to sync and reliably serve a wider range of subgraphs. | Raised from **5 subgraphs**. Announced 2026-10-13. From this date each daily run also checks the earlier days still in the 28 day window against the new minimum |
| **Subgraph Coverage** | Indexers must serve at least 1 qualifying query on each of **≥10 subgraphs**, or **1 subgraph per 4M GRT** of total stake (rounded up) if that is greater, in a day for the day to count towards the **Indexer Activity** requirement. | 2026-11-17 | Updated | Indexing rewards depend on stake, so the indexers that receive the most rewards should do the most work. | Stage 1 of a minimum that scales with stake, towards 1 subgraph per 1M GRT. Announced 2026-11-03. From this date each daily run also checks the earlier days still in the 28 day window against the new minimum |
| **Subgraph Coverage** | Indexers must serve at least 1 qualifying query on each of **≥10 subgraphs**, or **1 subgraph per 3M GRT** of total stake (rounded up) if that is greater, in a day for the day to count towards the **Indexer Activity** requirement. | 2026-12-08 | Updated | Indexing rewards depend on stake, so the indexers that receive the most rewards should do the most work. | Stage 2 of a minimum that scales with stake, towards 1 subgraph per 1M GRT. Raised from **1 subgraph per 4M GRT**. Announced 2026-11-24 at Graph Office Hours. From this date each daily run also checks the earlier days still in the 28 day window against the new minimum |

---

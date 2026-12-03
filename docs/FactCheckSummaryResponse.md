

# FactCheckSummaryResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**projectId** | **Integer** |  |  |
|**enabled** | **Boolean** | Fact Check is on for the project. When false every count is zero. |  |
|**factSheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  |  [optional] |
|**from** | **LocalDate** |  |  |
|**to** | **LocalDate** |  |  |
|**model** | **String** | The AI model the counts are narrowed to, or null for all |  [optional] |
|**factsStatus** | **String** | The read of the brand&#39;s site: idle before the first read, building while it runs, ready once read, failed when the last read failed; null while Fact Check is off and for a fact sheet |  [optional] |
|**factsRefreshedAt** | **OffsetDateTime** |  |  [optional] |
|**firstResultsAt** | **OffsetDateTime** | When the first check against the website finished. Null until then, and for a fact sheet. |  [optional] |
|**firstCheck** | [**FactCheckSummaryResponseFirstCheck**](FactCheckSummaryResponseFirstCheck.md) |  |  [optional] |
|**answersChecked** | **Integer** | Answers checked in the window |  |
|**answersWithError** | **Integer** | Checked answers holding at least one confirmed error |  [optional] |
|**accuracy** | **BigDecimal** | Percentage of checked answers with no confirmed error, 0 to 100. Null until an answer was checked. |  |
|**answersWaiting** | **Integer** | Answers queued for a check, project-wide |  [optional] |
|**findingsVerifying** | **Integer** | Findings waiting for the second pass against the live site, project-wide |  [optional] |
|**findings** | [**FactCheckSummaryResponseFindings**](FactCheckSummaryResponseFindings.md) |  |  |
|**pagesStatingErrors** | **Integer** | Cited pages that state a confirmed error seen in the window |  [optional] |
|**granularity** | **String** | The tracking period of accuracy_series: day, week or month, from the account tracking cadence; null while Fact Check is off |  [optional] |
|**accuracySeries** | [**List&lt;FactCheckSeriesPoint&gt;**](FactCheckSeriesPoint.md) | Accuracy per tracking period, only for periods with checked answers |  |
|**appUrl** | **String** | The Fact Check page in the app |  [optional] |
|**requestId** | **String** |  |  [optional] |




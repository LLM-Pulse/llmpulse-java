

# FactCheckFindingResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **Integer** |  |  |
|**title** | **String** | What the AI answers say |  |
|**truth** | **String** | What is true, from the brand&#39;s facts |  [optional] |
|**topic** | [**TopicEnum**](#TopicEnum) |  |  |
|**severity** | [**SeverityEnum**](#SeverityEnum) |  |  |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**fixedAt** | **OffsetDateTime** | When someone marked the source of the error fixed |  [optional] |
|**projectId** | **Integer** |  |  |
|**factSheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  |  [optional] |
|**from** | **LocalDate** |  |  [optional] |
|**to** | **LocalDate** |  |  [optional] |
|**explanation** | **String** | Why the claim is wrong |  [optional] |
|**evidenceQuote** | **String** | What the brand&#39;s site says |  [optional] |
|**evidenceUrl** | **String** |  |  [optional] |
|**outdated** | **Boolean** | The claim was true once; the site has since changed |  [optional] |
|**firstSeenAt** | **OffsetDateTime** |  |  [optional] |
|**lastSeenAt** | **OffsetDateTime** |  |  [optional] |
|**ownSite** | **Boolean** | A page of the brand&#39;s own site states it |  [optional] |
|**fact** | [**FactCheckFindingResponseAllOfFact**](FactCheckFindingResponseAllOfFact.md) |  |  [optional] |
|**answers** | **Integer** | Answers in the window that repeat it |  |
|**share** | **BigDecimal** | Percentage of the answers checked in the window that repeat it, 0 to 100 |  |
|**models** | [**List&lt;FactCheckFindingResponseAllOfModels&gt;**](FactCheckFindingResponseAllOfModels.md) | Answers that repeat it per AI model, all time |  |
|**examples** | [**List&lt;FactCheckFindingResponseAllOfExamples&gt;**](FactCheckFindingResponseAllOfExamples.md) | The latest answers that repeat it, all time (at most 5) |  |
|**pagesChecked** | **Boolean** | False while the cited pages are still being read |  [optional] |
|**pages** | [**List&lt;FactCheckFindingResponseAllOfPages&gt;**](FactCheckFindingResponseAllOfPages.md) | Cited pages that state the error |  |
|**granularity** | **String** | The tracking period of series: day, week or month; null for a not_error finding |  [optional] |
|**series** | [**List&lt;FactCheckSeriesPoint&gt;**](FactCheckSeriesPoint.md) | Share of the answers checked that repeat it, per tracking period |  |
|**fixImpact** | [**FactCheckFindingResponseAllOfFixImpact**](FactCheckFindingResponseAllOfFixImpact.md) |  |  [optional] |
|**appUrl** | **String** |  |  [optional] |
|**requestId** | **String** |  |  [optional] |



## Enum: TopicEnum

| Name | Value |
|---- | -----|
| PRICING | &quot;pricing&quot; |
| PLANS | &quot;plans&quot; |
| PRODUCT | &quot;product&quot; |
| POLICIES | &quot;policies&quot; |
| SUPPORT | &quot;support&quot; |
| COMPANY | &quot;company&quot; |
| COVERAGE | &quot;coverage&quot; |
| OTHER | &quot;other&quot; |



## Enum: SeverityEnum

| Name | Value |
|---- | -----|
| HIGH | &quot;high&quot; |
| MEDIUM | &quot;medium&quot; |
| LOW | &quot;low&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| CONFIRMED | &quot;confirmed&quot; |
| PARTLY_TRUE | &quot;partly_true&quot; |
| NOT_ERROR | &quot;not_error&quot; |




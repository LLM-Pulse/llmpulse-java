

# FactCheckFindingsResponseDataInner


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
|**answers** | **Integer** | Answers in the window that repeat it |  |
|**share** | **BigDecimal** | Percentage of the answers checked in the window that repeat it, 0 to 100 |  |
|**lastSeenAt** | **OffsetDateTime** | The latest answer in the window that repeats it |  [optional] |
|**ownSite** | **Boolean** | A page of the brand&#39;s own site states it, so the fix is on that site |  [optional] |
|**factId** | **Integer** | The fact it contradicts (GET /fact_check/facts) |  [optional] |
|**appUrl** | **String** | The finding&#39;s page in the app |  [optional] |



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




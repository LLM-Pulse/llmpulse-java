

# FactCheckFindingFields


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




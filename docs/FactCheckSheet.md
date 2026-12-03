

# FactCheckSheet


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **Integer** | Pass it as fact_sheet_id to the other Fact Check endpoints |  |
|**name** | **String** |  |  |
|**period** | **String** | The period its facts cover, such as 9M 2026; null when its facts are simply true now |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) | draft: checks nothing yet; active: checks answers; archived: replaced, ended or stopped, keeps its results |  |
|**checksFrom** | **LocalDate** | It checks answers from this day |  |
|**checksUntil** | **LocalDate** | The last day it checks answers, or null to check until another fact sheet replaces it |  [optional] |
|**collection** | [**FactCheckSheetCollection**](FactCheckSheetCollection.md) |  |  [optional] |
|**facts** | **Integer** | Accepted facts it checks answers against |  |
|**answersChecked** | **Integer** | Answers it checked to date |  |
|**errors** | **Integer** | Its confirmed errors |  |
|**createdAt** | **OffsetDateTime** |  |  [optional] |
|**appUrl** | **String** | The fact sheet&#39;s results in the app |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| DRAFT | &quot;draft&quot; |
| ACTIVE | &quot;active&quot; |
| ARCHIVED | &quot;archived&quot; |






# FactCheckFindingResponseAllOfPages


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**url** | **String** |  |  [optional] |
|**domain** | **String** |  |  [optional] |
|**title** | **String** |  |  [optional] |
|**ownership** | [**OwnershipEnum**](#OwnershipEnum) |  |  [optional] |
|**verdict** | [**VerdictEnum**](#VerdictEnum) | states_wrong: the page states the error; both: it states the error and the truth |  [optional] |
|**citedIn** | **Integer** | Answers that cite the page next to the error |  [optional] |
|**quote** | **String** |  |  [optional] |
|**action** | [**ActionEnum**](#ActionEnum) |  |  [optional] |



## Enum: OwnershipEnum

| Name | Value |
|---- | -----|
| OWNED | &quot;owned&quot; |
| COMPETITOR | &quot;competitor&quot; |
| THIRD_PARTY | &quot;third_party&quot; |



## Enum: VerdictEnum

| Name | Value |
|---- | -----|
| STATES_WRONG | &quot;states_wrong&quot; |
| BOTH | &quot;both&quot; |



## Enum: ActionEnum

| Name | Value |
|---- | -----|
| UPDATE_PAGE | &quot;update_page&quot; |
| REQUEST_CORRECTION | &quot;request_correction&quot; |
| PUBLISH_CORRECTION | &quot;publish_correction&quot; |




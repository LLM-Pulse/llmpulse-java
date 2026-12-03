

# FactCheckFactsResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**projectId** | **Integer** |  |  |
|**enabled** | **Boolean** | Fact Check is on for the project. When false data is empty. |  |
|**filters** | [**FactCheckFactsResponseFilters**](FactCheckFactsResponseFilters.md) |  |  [optional] |
|**maxFacts** | **Integer** | The most facts that can be active at once |  [optional] |
|**factsStatus** | **String** | idle, building, ready or failed, as in GET /fact_check/summary; null while Fact Check is off |  [optional] |
|**factsRefreshedAt** | **OffsetDateTime** |  |  [optional] |
|**total** | **Integer** |  |  |
|**data** | [**List&lt;FactCheckFact&gt;**](FactCheckFact.md) |  |  |
|**requestId** | **String** |  |  [optional] |






# FactCheckFindingResponseAllOfFact

The fact it contradicts; null when the finding has none

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **Integer** |  |  |
|**statement** | **String** |  |  |
|**topic** | [**TopicEnum**](#TopicEnum) |  |  |
|**status** | **String** | active (in use), conflict (waiting for the team to pick a side), off (turned off by the team); a finding&#39;s fact may also be superseded or rejected |  |
|**period** | **String** | The period a fact sheet&#39;s figure covers; null for a fact that is simply true now and for every fact read from the website |  [optional] |
|**origin** | [**OriginEnum**](#OriginEnum) | site or verification: read from the brand&#39;s website; customer_choice, customer_edit, manual: set by the brand&#39;s team |  |
|**team** | **Boolean** | Set by the brand&#39;s team rather than read from the site |  |
|**sourceUrl** | **String** |  |  [optional] |
|**observedOn** | **LocalDate** | When the site was read for it |  [optional] |
|**originalStatement** | **String** | The site&#39;s wording, when the team reworded the fact |  [optional] |
|**conflictKey** | **String** | Groups a conflict&#39;s options (the team&#39;s fact and what the site says against it) |  [optional] |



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



## Enum: OriginEnum

| Name | Value |
|---- | -----|
| SITE | &quot;site&quot; |
| VERIFICATION | &quot;verification&quot; |
| CUSTOMER_CHOICE | &quot;customer_choice&quot; |
| CUSTOMER_EDIT | &quot;customer_edit&quot; |
| MANUAL | &quot;manual&quot; |




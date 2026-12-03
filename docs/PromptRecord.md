

# PromptRecord


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **Integer** |  |  |
|**promptText** | **String** |  |  |
|**collectionId** | **Integer** | Primary tag, when the prompt has one |  |
|**collectionIds** | **List&lt;Integer&gt;** | Every tag the prompt belongs to |  |
|**tags** | [**List&lt;TagRef&gt;**](TagRef.md) |  |  |
|**countryCode** | **String** |  |  |
|**languageCode** | **String** |  |  |
|**location** | [**TrackingLocation**](TrackingLocation.md) |  |  [optional] |
|**locationId** | **Integer** | Saved tracking location ID, or null for country-level prompts |  [optional] |
|**locationLabel** | **String** | Saved tracking location label, or null for country-level prompts |  [optional] |
|**locationKind** | **String** | Saved tracking location kind (city, neighborhood or point), or null for country-level prompts |  [optional] |
|**promptType** | **String** | Search intent: informational, navigational, commercial or transactional. Null until the prompt is classified |  |
|**brandKind** | **String** | Brand focus: brand, brand_other or non_brand. Null until the prompt is classified |  |
|**lastExecutedAt** | **OffsetDateTime** | Null until the prompt has run |  |
|**tracked** | **Boolean** | Whether scheduled runs include this prompt. False when its project is paused or beyond the plan&#39;s project limit, when the prompt is beyond the plan&#39;s prompt limit (the oldest prompts up to the limit run), or while a located prompt is waiting for location tracking rollout |  |
|**untrackedReason** | **String** | Why tracked is false: pitch_project, paused, project_limit, prompt_limit or location_pending. Null when tracked |  |
|**appUrl** | **URI** | Opens this prompt in the app. The link names its project, so it opens there for any user with access to that project |  |




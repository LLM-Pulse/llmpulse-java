

# ApiErrorError


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**code** | [**CodeEnum**](#CodeEnum) |  |  [optional] |
|**message** | **String** |  |  [optional] |
|**meta** | **Object** | Extra detail for some codes. A not-connected or access-revoked error from the Search Console, Bing Webmaster Tools, AI traffic, web analytics or agent traffic endpoints carries connect_url, the in-app page where the user connects or reconnects the source. Deleting a prompt of a pitch project that has run is refused with reason pitch_prompts_frozen. |  [optional] |



## Enum: CodeEnum

| Name | Value |
|---- | -----|
| ERR_MISSING_AUTH | &quot;ERR_MISSING_AUTH&quot; |
| ERR_INVALID_API_KEY | &quot;ERR_INVALID_API_KEY&quot; |
| ERR_REVOKED_API_KEY | &quot;ERR_REVOKED_API_KEY&quot; |
| ERR_INSUFFICIENT_SCOPE | &quot;ERR_INSUFFICIENT_SCOPE&quot; |
| ERR_INSUFFICIENT_PERMISSION | &quot;ERR_INSUFFICIENT_PERMISSION&quot; |
| ERR_KEY_PROJECT_SCOPED | &quot;ERR_KEY_PROJECT_SCOPED&quot; |
| ERR_PLAN_REQUIRED | &quot;ERR_PLAN_REQUIRED&quot; |
| ERR_INTEGRATION_UNAVAILABLE | &quot;ERR_INTEGRATION_UNAVAILABLE&quot; |
| ERR_GENERATION_FAILED | &quot;ERR_GENERATION_FAILED&quot; |
| ERR_ACCOUNT_INACTIVE | &quot;ERR_ACCOUNT_INACTIVE&quot; |
| ERR_DRAFT_NOT_FOUND | &quot;ERR_DRAFT_NOT_FOUND&quot; |
| ERR_DRAFT_STATE | &quot;ERR_DRAFT_STATE&quot; |
| ERR_PROJECT_NOT_FOUND | &quot;ERR_PROJECT_NOT_FOUND&quot; |
| ERR_NOT_FOUND | &quot;ERR_NOT_FOUND&quot; |
| ERR_SEARCH_CONSOLE_NOT_CONNECTED | &quot;ERR_SEARCH_CONSOLE_NOT_CONNECTED&quot; |
| ERR_SEARCH_CONSOLE_ACCESS_REVOKED | &quot;ERR_SEARCH_CONSOLE_ACCESS_REVOKED&quot; |
| ERR_SEARCH_CONSOLE_UPSTREAM | &quot;ERR_SEARCH_CONSOLE_UPSTREAM&quot; |
| ERR_CMS_NOT_CONNECTED | &quot;ERR_CMS_NOT_CONNECTED&quot; |
| ERR_CMS_ACCESS_REVOKED | &quot;ERR_CMS_ACCESS_REVOKED&quot; |
| ERR_CMS_REJECTED | &quot;ERR_CMS_REJECTED&quot; |
| ERR_CMS_UPSTREAM | &quot;ERR_CMS_UPSTREAM&quot; |
| ERR_AI_TRAFFIC_NOT_CONNECTED | &quot;ERR_AI_TRAFFIC_NOT_CONNECTED&quot; |
| ERR_WEB_ANALYTICS_NOT_CONNECTED | &quot;ERR_WEB_ANALYTICS_NOT_CONNECTED&quot; |
| ERR_WEB_ANALYTICS_INVALID_QUERY | &quot;ERR_WEB_ANALYTICS_INVALID_QUERY&quot; |
| ERR_WEB_ANALYTICS_ACCESS_REVOKED | &quot;ERR_WEB_ANALYTICS_ACCESS_REVOKED&quot; |
| ERR_WEB_ANALYTICS_UPSTREAM | &quot;ERR_WEB_ANALYTICS_UPSTREAM&quot; |
| ERR_AGENT_TRAFFIC_NOT_CONNECTED | &quot;ERR_AGENT_TRAFFIC_NOT_CONNECTED&quot; |
| ERR_BING_WEBMASTER_NOT_CONNECTED | &quot;ERR_BING_WEBMASTER_NOT_CONNECTED&quot; |
| ERR_LOCATION_IN_USE | &quot;ERR_LOCATION_IN_USE&quot; |
| ERR_LOCATION_AMBIGUOUS | &quot;ERR_LOCATION_AMBIGUOUS&quot; |
| ERR_INVALID_PARAM | &quot;ERR_INVALID_PARAM&quot; |
| ERR_INVALID_RANGE | &quot;ERR_INVALID_RANGE&quot; |
| ERR_LIMIT_REACHED | &quot;ERR_LIMIT_REACHED&quot; |
| ERR_QUOTA_EXCEEDED | &quot;ERR_QUOTA_EXCEEDED&quot; |
| ERR_STALE_CONTENT | &quot;ERR_STALE_CONTENT&quot; |
| ERR_RATE_LIMITED | &quot;ERR_RATE_LIMITED&quot; |




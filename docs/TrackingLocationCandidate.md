

# TrackingLocationCandidate

Unsaved candidate location returned by GET /locations/lookup or ERR_LOCATION_AMBIGUOUS

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**label** | **String** |  |  |
|**kind** | [**KindEnum**](#KindEnum) |  |  |
|**latitude** | **BigDecimal** |  |  |
|**longitude** | **BigDecimal** |  |  |
|**radiusM** | **Integer** |  |  |
|**countryCode** | **String** |  |  |
|**region** | **String** |  |  |
|**city** | **String** |  |  |
|**district** | **String** |  |  |
|**postalCode** | **String** |  |  |
|**timezone** | **String** |  |  |



## Enum: KindEnum

| Name | Value |
|---- | -----|
| CITY | &quot;city&quot; |
| NEIGHBORHOOD | &quot;neighborhood&quot; |
| POINT | &quot;point&quot; |




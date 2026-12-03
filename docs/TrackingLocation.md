

# TrackingLocation

Canonical tracking location saved on a project (city, neighborhood or exact point). Coordinates, kind and country_code are fixed after creation. Null when a prompt is country-level.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **Integer** |  |  |
|**label** | **String** | Display label unique within the project |  |
|**kind** | [**KindEnum**](#KindEnum) | Location precision: city (~10 km), neighborhood (~1.5 km) or point (~300 m) |  |
|**latitude** | **BigDecimal** | Latitude in decimal degrees (-90 to 90), rounded to 6 decimal places |  |
|**longitude** | **BigDecimal** | Longitude in decimal degrees (-180 to 180), rounded to 6 decimal places |  |
|**radiusM** | **Integer** | Radius in meters implied by kind (10000 for city, 1500 for neighborhood, 300 for point) |  |
|**countryCode** | **String** | ISO 3166-1 alpha-2 country code |  |
|**region** | **String** | State, province or region name |  |
|**city** | **String** | City name |  |
|**district** | **String** | District or neighborhood name |  |
|**postalCode** | **String** | Postal code |  |
|**timezone** | **String** | IANA timezone identifier (e.g. Europe/Madrid) |  |



## Enum: KindEnum

| Name | Value |
|---- | -----|
| CITY | &quot;city&quot; |
| NEIGHBORHOOD | &quot;neighborhood&quot; |
| POINT | &quot;point&quot; |




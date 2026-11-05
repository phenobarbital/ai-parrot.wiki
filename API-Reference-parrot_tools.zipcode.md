# parrot_tools.zipcode

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/zipcode.py)

ZipcodeAPI Toolkit - A unified toolkit for zipcode operations.

## Alias `AbstractToolkit`

Re-exported from [`parrot_tools.toolkit.AbstractToolkit`](ref:parrot_tools.toolkit).

## Class `BasicZipcodeInput`

Basic input schema for zipcode operations.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `zipcode` | `Union[str, int]` |  | The zipcode |
| `unit` | `Optional[str]` | `'degrees'` | Unit for coordinates (degrees, radians) |

## Class `CityToZipcodesInput`

Input schema for city to zipcodes lookup.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `city` | `str` |  | The city name |
| `state` | `str` |  | The state abbreviation (e.g., 'FL', 'CA') |

## Class `ZipcodeAPIToolkit`

Toolkit for interacting with ZipcodeAPI service.

Provides methods for:
- Getting zipcode location information
- Calculating distance between zipcodes
- Finding zipcodes within a radius
- Finding zipcodes for a city/state

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `api_key` | `Optional[str]` | `None` | ZipcodeAPI key. If None, will use config.get('ZIPCODE_API_KEY') |
| `**kwargs` |  | `{}` | Additional toolkit configuration |

### Method `ZipcodeAPIToolkit.get_zipcode_location`

Get geographical information for a zipcode including city, state, latitude, longitude, and timezone.

`get_zipcode_location(zipcode: Union[str, int], unit: str = 'degrees') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `zipcode` | `Union[str, int]` |  | The zipcode to lookup |
| `unit` | `str` | `'degrees'` | Unit for coordinates (degrees, radians) |

Returns: `Dict[str, Any]` — Dictionary with location information

### Method `ZipcodeAPIToolkit.calculate_zipcode_distance`

Calculate the distance between two zipcodes.

`calculate_zipcode_distance(zipcode1: Union[str, int], zipcode2: Union[str, int], unit: str = 'mile') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `zipcode1` | `Union[str, int]` |  | First zipcode |
| `zipcode2` | `Union[str, int]` |  | Second zipcode |
| `unit` | `str` | `'mile'` | Unit of distance (mile, km) |

Returns: `Dict[str, Any]` — Dictionary with distance information

### Method `ZipcodeAPIToolkit.find_zipcodes_in_radius`

Find all zipcodes within a given radius of a center zipcode.

`find_zipcodes_in_radius(zipcode: Union[str, int], radius: int = 5, unit: str = 'mile') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `zipcode` | `Union[str, int]` |  | Center zipcode |
| `radius` | `int` | `5` | Search radius |
| `unit` | `str` | `'mile'` | Unit of distance (mile, km) |

Returns: `Dict[str, Any]` — Dictionary with list of zipcodes in radius

### Method `ZipcodeAPIToolkit.get_city_zipcodes`

Get all zipcodes for a given city and state.

`get_city_zipcodes(city: str, state: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `city` | `str` |  | City name |
| `state` | `str` |  | State abbreviation (e.g., 'FL', 'CA') |

Returns: `Dict[str, Any]` — Dictionary with list of zipcodes for the city

### Method `ZipcodeAPIToolkit.get_multiple_locations`

Get location information for multiple zipcodes.

`get_multiple_locations(zipcodes: List[Union[str, int]], unit: str = 'degrees') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `zipcodes` | `List[Union[str, int]]` |  | List of zipcodes to lookup |
| `unit` | `str` | `'degrees'` | Unit for coordinates |

Returns: `Dict[str, Any]` — Dictionary mapping zipcodes to their location info

### Method `ZipcodeAPIToolkit.validate_zipcode`

Validate if a zipcode exists and return basic info.

`validate_zipcode(zipcode: Union[str, int]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `zipcode` | `Union[str, int]` |  | Zipcode to validate |

Returns: `Dict[str, Any]` — Dictionary with validation result and basic info if valid

## Class `ZipcodeDistanceInput`

Input schema for zipcode distance calculation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `zipcode1` | `Union[str, int]` |  | The first zipcode |
| `zipcode2` | `Union[str, int]` |  | The second zipcode |
| `unit` | `Optional[str]` | `'degrees'` | Unit for coordinates (degrees, radians) |

## Class `ZipcodeRadiusInput`

Input schema for zipcode radius search.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `zipcode` | `Union[str, int]` |  | The center zipcode |
| `radius` | `int` | `5` | The radius in miles |
| `unit` | `Optional[str]` | `'degrees'` | Unit for coordinates (degrees, radians) |

## Alias `tool_schema`

Re-exported from [`parrot_tools.decorators.tool_schema`](ref:parrot_tools.decorators).

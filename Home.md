# PlacesSearchBar

<table>
<tbody>
<tr>
<td><a href="#autocompleteprediction">AutoCompletePrediction</a></td>
<td><a href="#autocompleteresult">AutoCompleteResult</a></td>
</tr>
<tr>
<td><a href="#locationbias">LocationBias</a></td>
<td><a href="#place">Place</a></td>
</tr>
<tr>
<td><a href="#places">Places</a></td>
<td><a href="#placesbar">PlacesBar</a></td>
</tr>
<tr>
<td><a href="#placesretrievedeventhandler">PlacesRetrievedEventHandler</a></td>
<td><a href="#placetype">PlaceType</a></td>
</tr>
</tbody>
</table>


## AutoCompletePrediction

Auto complete prediction.

### Description

Gets or sets the description.

#### Value

The description.

### ID

Gets or sets the identifier.

#### Value

The identifier.

### Place_ID

Gets or sets the place identifier.

#### Value

The place identifier.

### Reference

Gets or sets the reference.

#### Value

The reference.


## AutoCompleteResult

Auto complete result.

### AutoCompletePlaces

Gets or sets the auto complete places.

#### Value

The auto complete places.

### Status

Gets or sets the status.

#### Value

The status.


## LocationBias

LocationBias object enables location biasing for PlacesBar Google Places API requests

### Constructor(latitude, longitude, radius)

Initializes a new instance of the <a href="#locationbias">LocationBias</a> class.

| Name | Description |
| ---- | ----------- |
| latitude | *System.Double*<br>Latitude. |
| longitude | *System.Double*<br>Longitude. |
| radius | *System.Int32*<br>Radius. |

### latitude

The latitude.

### longitude

The longitude.

### radius

The radius.

### ToString

Returns a formatted <a href="#system.string">System.String</a> that represents the current <a href="#locationbias">LocationBias</a> for PlacesBar API calls.

#### Returns

A formatted <a href="#system.string">System.String</a> that represents the current <a href="#locationbias">LocationBias</a> for PlacesBar API calls..


## Place

Place.

### Constructor(jsonObject)

Initializes a new instance of the <a href="#place">Place</a> class.

| Name | Description |
| ---- | ----------- |
| jsonObject | *Newtonsoft.Json.Linq.JObject*<br>Json object. |

### Latitude

Gets or sets the latitude.

#### Value

The latitude.

### Longitude

Gets or sets the longitude.

#### Value

The longitude.

### Name

Gets or sets the name.

#### Value

The name.

### Raw

Gets or sets the raw.

#### Value

The raw.


## Places

Places.

### CreateDetailsRequestUri(place_id, apiKey)

Creates the details request URI.

#### Returns

The details request URI.

| Name | Description |
| ---- | ----------- |
| place_id | *System.String*<br>Place identifier. |
| apiKey | *System.String*<br>API key. |

### GetPlace(placeID, apiKey)

Gets the place.

#### Returns

The place.

| Name | Description |
| ---- | ----------- |
| placeID | *System.String*<br>Place identifier. |
| apiKey | *System.String*<br>API key. |


## PlacesBar

Places bar.

### Constructor

Initializes a new instance of the <a href="#placesbar">PlacesBar</a> class.

### apiKey

The API key.

### ApiKey

Gets or sets the API key.

#### Value

The API key.

### Bias

Gets or sets the location bias.

#### Value

The bias.

### CreatePredictionsUri(newTextValue)

Creates the predictions URI.

#### Returns

The predictions URI.

| Name | Description |
| ---- | ----------- |
| newTextValue | *System.String*<br>New text value. |

### GetPlaces(newTextValue)

Calls the Google Places API to retrieve autofill suggestions

#### Returns

The places.

| Name | Description |
| ---- | ----------- |
| newTextValue | *System.String*<br>New text value. |

### locationBias

The location bias.

### minimumSearchText

The minimum search text.

### MinimumSearchText

Gets or sets the minimum search text.

#### Value

The minimum search text.

### OnTextChanged(sender, e)

Handles changes to search text.

| Name | Description |
| ---- | ----------- |
| sender | *System.Object*<br>Sender. |
| e | *Xamarin.Forms.TextChangedEventArgs*<br>E. |

### PlacesRetrieved

The places retrieved handler.

### placeType

The place type.

### PlaceTypeValue(type)

Returns a string representation of the specified place type.

#### Returns

The type value.

| Name | Description |
| ---- | ----------- |
| type | *DurianCode.PlacesSearchBar.PlaceType*<br>Type. |

### Type

Gets or sets the place type.

#### Value

The type.


## PlacesRetrievedEventHandler

Places retrieved event handler.


## PlaceType

Place type.

### Address

Get address place types

### All

Get all place types

### Cities

Get city place types

### Establishment

Get establishment place types

### Geocode

Get geocode place types

### Regions

Get regional place types

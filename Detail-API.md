
- The detail API endpoint can be used to get more detailed information for different subject matters such as restaurants and locations. The endpoint follows the format `detail/{subjectMatter}`. Ex: `detail/restaurant` to get detailed info about a specific restaurant or `detail/location` to get specific location about a location such as latitude and longitude data

# Restaurant
  - Not yet implemented

# Location
## Usage Example:
```javascript
const url = "http://localhost:8000/api/detail/location";

const options = {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    id: "c2523974-0f10-358d-8de9-8de58a6abcd1",
    provider: "uber_places",
    addressLine1: "Los Angeles International Airport (LAX)",
    addressLine2: "1 World Way, Los Angeles",
  }),
};

fetch(url, options)
  .then((res) => res.json())
  .then((json) => console.log(json))
  .catch((err) => console.error("error:" + err));
```

- `LocationData` is an object that can be acquired using the `autocomplete/location` endpoint

## Response Example
```json
{
  "address": {
    "address1": "Los Angeles International Airport (LAX)",
    "address2": "1 World Way, Los Angeles",
    "aptOrSuite": "",
    "eaterFormattedAddress": "1 World Way, Los Angeles, CA 90045, US",
    "subtitle": "1 World Way, Los Angeles",
    "title": "Los Angeles International Airport (LAX)",
    "uuid": ""
  },
  "latitude": 33.9431702,
  "longitude": -118.4001692,
  "reference": "c2523974-0f10-358d-8de9-8de58a6abcd1",
  "referenceType": "uber_places",
  "type": "uber_places",
  "source": "manual_auto_complete",
  "addressComponents": {
    "countryCode": "US",
    "firstLevelSubdivisionCode": "CA",
    "city": "Los Angeles",
    "postalCode": "90045"
  },
  "originType": "user_autocomplete"
}
```

The response above can be passed to `/set/location` to set the location for the current session. After the location has been set, the `/search` api can be called to obtain results in a specific location.
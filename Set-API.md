- The set API endpoint can be used to set values in the backend or retrieve data to be set in the frontend in the form of cookies.

# location
  - Wraps Postmate's set location API.
  - Set location to be used for searching. This endpoint does not return anything, but sets a cookie with the Postmates location data that must be sent back in a call's header to make use of that location for search results.

## Usage Example
```javascript
const url = "http://localhost:8000/api/set/location";

const options = {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    address: {
      address1: "Los Angeles International Airport (LAX)",
      address2: "1 World Way, Los Angeles",
      aptOrSuite: "",
      eaterFormattedAddress: "1 World Way, Los Angeles, CA 90045, US",
      subtitle: "1 World Way, Los Angeles",
      title: "Los Angeles International Airport (LAX)",
      uuid: "",
    },
    latitude: 33.9431702,
    longitude: -118.4001692,
    reference: "c2523974-0f10-358d-8de9-8de58a6abcd1",
    referenceType: "uber_places",
    type: "uber_places",
    source: "manual_auto_complete",
    addressComponents: {
      countryCode: "US",
      firstLevelSubdivisionCode: "CA",
      city: "Los Angeles",
      postalCode: "90045",
    },
    originType: "user_autocomplete",
  }),
};

fetch(url, options)
  .then((res) => res.json())
  .then((json) => console.log(json))
  .catch((err) => console.error("error:" + err));

```

## Response Example
 - The response is empty. Cookies with the `Set-Cookie` header are returned and set in the browser. Those cookies are used for all subsequent search requests to obtain results for the set location.
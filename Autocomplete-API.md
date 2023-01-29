  - The following are autocomplete APIs, these can be called repetitively for quick searches. The endpoints follow the format `/autocomplete/{specificAction}` ex: `/autocomplete/location` for auto completing location info or `autocomplete/search` for autocompleting service search results

# Autocomplete Location
  - The autocomplete location API wraps Postmates's/UberEats' Web autocomplete location API

 ## Usage Example:
 ```javascript
const url = "http://localhost:8000/api/autocomplete/location";

const options = {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ query: "los ang" }),
};

fetch(url, options)
  .then((res) => res.json())
  .then((json) => console.log(json))
  .catch((err) => console.error("error:" + err));
 ```

 ## Response Example:
 ```json
 [
   {
     "id": "c2523974-0f10-358d-8de9-8de58a6abcd1",
     "provider": "uber_places",
     "addressLine1": "Los Angeles International Airport (LAX)",
     "addressLine2": "1 World Way, Los Angeles"
   },
   {
     "id": "ChIJE9on3F3HwoAR9AhGJW_fL-I",
     "provider": "google_places",
     "addressLine1": "Los Angeles",
     "addressLine2": "CA, USA"
   },
   {
     "id": "72e67e9e-cb47-376c-f40e-df08fb63e1e6",
     "provider": "uber_places",
     "addressLine1": "Terminal 6",
     "addressLine2": "Gates 60 - 69, Los Angeles International Airport (LAX), Los Angeles"
   },
   {
     "id": "71124a11-c28a-3340-b39d-cd887ce01f52",
     "provider": "uber_places",
     "addressLine1": "Terminal 2",
     "addressLine2": "Gates 21 - 28, Los Angeles International Airport (LAX), Los Angeles"
   },
   {
     "id": "863e5e44-1bae-335b-b7bf-0474d7d7d484",
     "provider": "uber_places",
     "addressLine1": "Los Angeles Airport Marriott",
     "addressLine2": "5855 W Century Blvd, Los Angeles"
   }
 ]
 ```

- The above data can be passed into the `detail/location` api endpoint to get more detailed information about a location such as latitude and longitude info.

# Autocomplete Search
  - Not yet implemented

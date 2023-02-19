- The get API endpoint can be used to get values in the backend or retrieve data to be set in the frontend in the form of cookies.

# Popular Restaurants
  - Wraps GrubHub's search API.
  - Get the popular restaurants to based on the location set by the set location API.  

## Usage Example
```javascript
const url = "http://localhost:8000/api/get/popularPicks";

const options = {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  credentials: "include",
  body: JSON.stringify({
    query: "",
  });
};

fetch(url, options)
  .then((res) => res.json())
  .then((json) => console.log(json))
  .catch((err) => console.error("error:" + err));

```
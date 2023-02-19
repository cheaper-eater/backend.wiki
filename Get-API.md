- The get API endpoint can be used to get values in the backend or retrieve data to be set in the frontend in the form of cookies.

# Popular Restaurants
  - Wraps GrubHub's search API.
  - Get the popular restaurants based on the location set by the set location API.  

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

#Response example

```javascript
{

***
"stores": [***
		{
			"id": "297343",
			"title": "Benny's Tacos & Chicken Rotisserie Los Angeles",
			"location": {
				"latitude": "33.959984",
				"longitude": "-118.416859"
			},
			"deliveryFee": 500,
			"estimatedDeliveryTime": 40,
			"rating": 4.694454897580232,
			"image": "https://media-cdn.grubhub.com/image/upload/v1603382455/uupzhkacdww3nfzhk04z.jpg"
		},
		{
			"id": "2032165",
			"title": "Jame Enoteca",
			"location": {
				"latitude": "33.91825485",
				"longitude": "-118.41638947"
			},
			"deliveryFee": 0,
			"estimatedDeliveryTime": 30,
			"rating": 4.760706512547785,
			"image": "https://media-cdn.grubhub.com/image/upload/v1585942266/k6lda1wxocy6uo3xkcsy.png"
		},
		{
			"id": "2469328",
			"title": "Mr Fries Man",
			"location": {
				"latitude": "33.96097564",
				"longitude": "-118.37589264"
			},
			"deliveryFee": 0,
			"estimatedDeliveryTime": 30,
			"rating": 4.244264495953916,
			"image": "https://media-cdn.grubhub.com/image/upload/v1606929074/xzgcso4nvldj3aippjdd.jpg"
		},
		{
			"id": "691824",
			"title": "Pita Cafe",
			"location": {
				"latitude": "33.95965957",
				"longitude": "-118.38014222"
			},
			"deliveryFee": 0,
			"estimatedDeliveryTime": 30,
			"rating": 4.355041927794847,
			"image": "https://res.cloudinary.com/grubhub/image/upload/v1517850881/xynxyyh9g9auxz2qkzbh.png"
		},
		{
			"id": "316686",
			"title": "Italy's Little Kitchen",
			"location": {
				"latitude": "33.96014785",
				"longitude": "-118.41932679"
			},
			"deliveryFee": 0,
			"estimatedDeliveryTime": 25,
			"rating": 4.711886966882099,
			"image": "https://res.cloudinary.com/grubhub/image/upload/v1452481989/tqk1w9erk4oujknzkwmp.png"
		},
		{
			"id": "1958158",
			"title": "Panda Express",
			"location": {
				"latitude": "33.94506454",
				"longitude": "-118.36468506"
			},
			"deliveryFee": 0,
			"estimatedDeliveryTime": 25,
			"rating": 4.679714599701086,
			"image": "https://media-cdn.grubhub.com/image/upload/v1594135709/lsx2d66qmidixfkmaqzj.png"
		},
		{
			"id": "82023",
			"title": "Golden Phoenix (Since 1952)",
			"location": {
				"latitude": "33.96020507",
				"longitude": "-118.37817383"
			},
			"deliveryFee": 0,
			"estimatedDeliveryTime": 30,
			"rating": 3.8647090461611704,
			"image": "https://media-cdn.grubhub.com/image/upload/v1529073544/rhanqhm5xswlejtg30xp.png"
		},
		{
			"id": "77484",
			"title": "Thai Talay",
			"location": {
				"latitude": "33.9611539",
				"longitude": "-118.4205356"
			},
			"deliveryFee": 400,
			"estimatedDeliveryTime": 45,
			"rating": 4.322442872763977,
			"image": "https://media-cdn.grubhub.com/image/upload/v1663962389/iq9joyfr4bauuwgqdvpc.jpg"
		},
		{
			"id": "2126703",
			"title": "Chipotle",
			"location": {
				"latitude": "33.91961669",
				"longitude": "-118.39672852"
			},
			"deliveryFee": 0,
			"estimatedDeliveryTime": 35,
			"rating": 4.293745442319923,
			"image": "https://media-cdn.grubhub.com/image/upload/v1595285513/pcizrfonnwrelygiynw2.png"
		},
		{
			"id": "1287892",
			"title": "Alejo's Presto Trattoria Italian Restaurant",
			"location": {
				"latitude": "33.96160125",
				"longitude": "-118.42108155"
			},
			"deliveryFee": 0,
			"estimatedDeliveryTime": 30,
			"rating": 4.082582231391613,
			"image": "https://media-cdn.grubhub.com/image/upload/v1565216795/zjy5tskwkq3zhplm25ny.png"
		},
		{
			"id": "338595",
			"title": "Taj India Palace",
			"location": {
				"latitude": "33.96227264",
				"longitude": "-118.42089844"
			},
			"deliveryFee": 0,
			"estimatedDeliveryTime": 35,
			"rating": 3.9985600497435128,
			"image": "https://res.cloudinary.com/grubhub/image/upload/v1472572880/fvleikp2zhcfabkkv2il.png"
		},
		{
			"id": "3360719",
			"title": "The Habit Burger Grill",
			"location": {
				"latitude": "33.91997528",
				"longitude": "-118.39645386"
			},
			"deliveryFee": 0,
			"estimatedDeliveryTime": 25,
			"rating": 3.4996362748202,
			"image": "https://media-cdn.grubhub.com/image/upload/v1664560593/r7a0clamd5yb59q3deqy.png"
		},
		{
			"id": "548711",
			"title": "Kanpai Japanese Sushi Bar & Grill",
			"location": {
				"latitude": "33.95875167",
				"longitude": "-118.39575959"
			},
			"deliveryFee": 0,
			"estimatedDeliveryTime": 30,
			"rating": 4.608285441772593,
			"image": "https://media-cdn.grubhub.com/image/upload/v1595254819/g8kjjdoesxni0bulbokx.jpg"
		},
		{
			"id": "1451297",
			"title": "Cluckin Bun",
			"location": {
				"latitude": "33.96104049",
				"longitude": "-118.37548066"
			},
			"deliveryFee": 0,
			"estimatedDeliveryTime": 25,
			"rating": 4.777190777002678,
			"image": "https://media-cdn.grubhub.com/image/upload/v1574401210/sqohgzjpxi2hvfdqx9uh.jpg"
		},
		{
			"id": "1406655",
			"title": "L&L Hawaiian Barbecue",
			"location": {
				"latitude": "33.93056869",
				"longitude": "-118.41558075"
			},
			"deliveryFee": 0,
			"estimatedDeliveryTime": 25,
			"rating": 4.431207913517539,
			"image": "https://media-cdn.grubhub.com/image/upload/v1617906340/w4mt82qqt8bcu0jikqnr.png"
		},
		{
			"id": "2048714",
			"title": "Chick-fil-A",
			"location": {
				"latitude": "33.92643737",
				"longitude": "-118.39577485"
			},
			"deliveryFee": 0,
			"estimatedDeliveryTime": 20,
			"rating": 4.273889497905092,
			"image": "https://media-cdn.grubhub.com/image/upload/v1594212458/ib7ntuy7tywctha0nyau.png"
		},
		{
			"id": "5524288",
			"title": "Eat Fantastic - (El Segundo)",
			"location": {
				"latitude": "33.92582321",
				"longitude": "-118.38387299"
			},
			"deliveryFee": 0,
			"estimatedDeliveryTime": 25,
			"rating": 0,
			"image": "https://media-cdn.grubhub.com/image/upload/v1674589915/l4quzxyaqxprdrgkaco7.png"
		},
		{
			"id": "1429277",
			"title": "El Tarasco Mexican Food",
			"location": {
				"latitude": "33.95910644",
				"longitude": "-118.39575959"
			},
			"deliveryFee": 0,
			"estimatedDeliveryTime": 25,
			"rating": 3.7315260930188843,
			"image": "https://media-cdn.grubhub.com/image/upload/v1570126786/jj9l31ey3uxu1ooskmiy.png"
		},
		{
			"id": "521851",
			"title": "Buffalo Wild Wings",
			"location": {
				"latitude": "33.97803497",
				"longitude": "-118.39195252"
			},
			"deliveryFee": 0,
			"estimatedDeliveryTime": 45,
			"rating": 3.5163318000699393,
			"image": "https://media-cdn.grubhub.com/image/upload/v1594068159/n1yln7xbloi7fvdtakyv.png"
		},
		{
			"id": "1135287",
			"title": "Vinny's Pizza",
			"location": {
				"latitude": "33.91904449",
				"longitude": "-118.41297913"
			},
			"deliveryFee": 0,
			"estimatedDeliveryTime": 35,
			"rating": 4.300970890722242,
			"image": "https://media-cdn.grubhub.com/image/upload/v1552586350/d4zy1rkmctxjlpjsnjua.png"
		}
	]
}
```
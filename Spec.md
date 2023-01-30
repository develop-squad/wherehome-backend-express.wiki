Domain<br/>
[wherehome-backend-express.vercel.app](https://wherehome-backend-express.vercel.app/)

***

## GET /api/bus_stations<br/>
### Request<br/>
pointX, pointY, radius<br/>
<br/>
### Example<br/>
`{ pointX: '127.0739528', pointY: '37.551046', radius: '10' }`

***

## GET /api/bus_routes<br/>
### Request<br/>
stationId
<br/>
### Example<br/>
`{ stationId: '100' }`

***

## GET /api/bus_stations_by_route<br/>
### Request<br/>
busRouteId
<br/>
### Example<br/>
`{ busRouteId: '100' }`

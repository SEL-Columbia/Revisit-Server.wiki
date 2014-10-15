## Basic API
The Revisit API adheres to the [FRED API specification](http://facilityregistry.org). Please refer to the FRED documentation for basic usage.

### Authentication
As per the FRED specification, the default authentication method Basic HTTP Authentication. At present, a username and password must be request from the Sustainable Engineering Lab in order to modify Revisit data. In the future, we plan to implement an API key system that will allow clients to interact fully with the REST API.

### Rate Limiting
In order to improve performance for all users, rate limiting is enforced on a per-IP basis. If designed properly, client applications should be able to use the Revisit API without exceeding these limits.

## Geo-Spatial Queries
In addition to the FRED API methods, the Revisit API offers several geo-spatial querying options. This is useful in situations where you want to get a list of facilities within a certain distance of a specified coordinate pair, or find all of the facilities within a given region.


--
### /facilities/near.json

Returns all of the sites within a given radius of the specified coordinate pair.

#### Parameters

`lat`: (required) latitude coordinate

`lng`: (required) longitude coordinate

`rad`: (required) radius in which to search, in kilometers

`units`: (optional) units for the radius, can be either 'km' or 'mi'; defaults to 'km'


#### Examples

Get facilities within 4 kilometers of (7.3859,5.113):

http://revisit.global/api/v0/facilities/near.json?lat=7.3859&lng=5.113&rad=4

Get facilities within 1 miles of (12.1859,9.113):

http://revisit.global/api/v0/facilities/near.json?lat=12.185&lng=9.11&rad=1&units=mi

--
### /facilities/near/[facility ID].json

Returns all of the sites within a given radius of the specified facility ID.

#### Parameters

`rad`: (required) radius in which to search, in kilometers

`units`: (optional) units for the radius, can be either 'km' or 'mi'; defaults to 'km'


#### Examples

Get facilities within 1 kilometers of facility with ID 542dafb6dc9d8f000048f500:

http://revisit.global/api/v0/facilities/near/542dafb6dc9d8f000048f500.json?rad=1

Get facilities within 2 miles of facility with ID 542dafb6dc9d8f000048f500

http://revisit.global/api/v0/facilities/near/542dafb6dc9d8f000048f500.json?rad=2&units=mi


--
### /facilities/within.json

Returns all of the sites within a given bounding box, specified by the southwest and northeast corners of the desired region.

#### Parameters

`swlat`: (required) Southwest latitude value

`swlng`: (required) Southwest longitude value

`nelat`: (required) Northeast latitude value

`nelng`: (required) Northwest longitude value


#### Examples

Get facilities within the bounding box [(7.3859,5.113),(7.4859,5.213)]:

http://revisit.global/api/v0/facilities/within.json?swlat=7.3859&swlng=5.113&nelat=7.4859&nelng=5.213

Get facilities within 2 miles of facility with ID 542dafb6dc9d8f000048f500

http://revisit.global/api/v0/facilities/near/542dafb6dc9d8f000048f500.json?rad=2&units=mi

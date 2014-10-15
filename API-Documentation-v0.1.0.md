## Basic API
The Revisit API adheres to the [FRED API specification](http://facilityregistry.org). Please refer to the FRED documentation for basic usage.

## Geo-Spatial Queries
In addition to the FRED API methods, the Revisit API offers several geo-spatial querying options. This is useful in situations where you want to get a list of facilities within a certain distance of a specified coordinate, or find all of the facilities within a given region.


--
### /facilities/near.json

#### Parameters

`lat`: (required) latitude coordinate

`lng`: (required) longitude coordinate

`rad`: (required) radius in which to search, in kilometers

`units`: (optional) units for the radius, can be either 'km' or 'mi'; defaults to 'km'


#### Examples

Get facilities within 4 kilometers of (7.3859,5.113):

[http://revisit.global/api/v0/facilities/near.json?lat=7.3859&lng=5.113&rad=4](http://revisit.global/api/v0/facilities/near.json?lat=7.3859&lng=5.113&rad=4)

Get facilities within 1 miles of (12.1859,9.113):

[http://revisit.global/api/v0/facilities/near.json?lat=12.185&lng=9.11&rad=1&units=mi](http://revisit.global/api/v0/facilities/near.json?lat=12.185&lng=9.11&rad=1&units=mi)

--
### /facilities/near/[facility ID].json

#### Parameters

`rad`: (required) radius in which to search, in kilometers

`units`: (optional) units for the radius, can be either 'km' or 'mi'; defaults to 'km'


#### Examples

Get facilities within 1 kilometers of facility with ID 542dafb6dc9d8f000048f500:

[http://revisit.global/api/v0/facilities/near/542dafb6dc9d8f000048f500.json?rad=1](http://revisit.global/api/v0/facilities/near/542dafb6dc9d8f000048f500.json?rad=1)

Get facilities within 2 miles of facility with ID 542dafb6dc9d8f000048f500

http://revisit.global/api/v0/facilities/near/542dafb6dc9d8f000048f500.json?rad=2&units=mi](http://revisit.global/api/v0/facilities/near/542dafb6dc9d8f000048f500.json?rad=2&units=mi)


## Revisit API

All API methods for v0.2.0 use the following root URL http://revisit.global/api/v0/. 
Currently NOT deployed.

#### Example

http://revisit.global/api/v0/facilities.json

## Basic API
The Revisit API adheres to the FRED API specification. Please refer to the [FRED documentation](http://facilityregistry.org) for basic usage.

### Authentication
As per the FRED specification, the default authentication method Basic HTTP Authentication. At present, a username and password must be requested from the Sustainable Engineering Lab in order to modify Revisit data. In the future, we plan to implement an API key system that will allow clients to interact fully with the REST API.

### Rate Limiting
In order to improve performance for all users, rate limiting is enforced on a per-IP basis. If designed properly, client applications should be able to use the Revisit API without exceeding these limits.

## Geo-Spatial Queries
In addition to the FRED API methods, the Revisit API offers several geo-spatial querying options. This is useful in situations where you want to get a list of facilities within a certain distance of a specified coordinate pair, or find all of the facilities within a given region. 

Note: All query parameters available on the facilities endpoint (defined in the FRED specification) also work here. 

--
### /facilities?near=lat,lng[&rad=num&units=mi]

Returns all of the sites within a given radius of the specified coordinate pair.
rad defaults to 0, units defaults to km.

#### Parameters

`near`: (required) latitude and longitude coordinate

`rad`: (optional) radius in which to search, in kilometers

`units`: (optional) units for the radius, can be either 'km' or 'mi'; defaults to 'km'

#### Examples

Get facilities within 4 kilometers of (7.3859,5.113):

http://revisit.global/api/v0/facilities.json?near=7.3859,5.113&rad=4

Get facilities within 1 miles of (12.1859,9.113):

http://revisit.global/api/v0/facilities.json?near=12.185,9.11&rad=1&units=mi

--
### /facilities.json?within=nlat,wlng,slat,elng[&sector=type]

Returns all of the sites within a given bounding box, specified by the north/south latitudes and east/west longitudes of the desired region.

#### Parameters

`within`: (required) North latitude value, west longitude value, south latitude value and east longitude value

`sector`: (optional) Sector type of the facilities to return.

#### Examples

Get health facilities within the bounding box [(7.4859,5.113),(7.3859,5.213)]:

http://revisit.global/api/v0/facilities.json?within=7.4859,5.113,7.3859,5.213&sector=health

## History and Rollback queries.

The Revisit API provides history for all facilities updated via the API. Specific facilities can be reverted, rolledback and viewed to see all changes done over time. These features can be accessed as additional query parameters to the facility site request.  

Note: Facilities added outside the API or facilities added via the bulk upload endpoint will not have their original state recorded. I.e version 0 == first update or first query to history.

--
### /facilities/uuid.json?hist

Returns all versions of the specified facility.

#### Parameters

`hist`: (required)

#### Examples

Get all updates to facility:

http://revisit.global/api/v0/facilities/542dafb5dc9d8f000045e374.json?hist

--
### /facilities/uuid.json?rollback=versionNum

Updates facility with the version specified by versionNum

#### Parameters

`rollback`: (required) a previous version number.

#### Examples

Rollback facility to original version:

http://revisit.global/api/v0/facilities/542dafb5dc9d8f000045e374.json?rollback=0

--
### /facilities/uuid.json?revert=versionNum

Reverts facility to version specified by versionNum. History is lost for versions greater then versionNum.

#### Parameters

`revert`: (required) a previous version number.

#### Examples

Revert facility to first recorded update:

http://revisit.global/api/v0/facilities/542dafb5dc9d8f000045e374.json?rollback=1

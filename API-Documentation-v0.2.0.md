## Revisit API

All API methods for v0.2.0 use the following root URL http://revisit.global/api/v0/. 

#### Example

http://revisit.global/api/v0/facilities.json

## Basic API
The Revisit API adheres to the FRED API specification. Please refer to the [FRED documentation](http://facilityregistry.org) for basic usage.

### Authentication
As per the FRED specification, the default authentication method Basic HTTP Authentication. At present, a username and password must be requested from the Sustainable Engineering Lab in order to modify Revisit data. In the future, we plan to implement an API key system that will allow clients to interact fully with the REST API.

### Rate Limiting
In order to improve performance for all users, rate limiting is enforced on a per-IP basis. If designed properly, client applications should be able to use the Revisit API without exceeding these limits.

## Modifications to the FRED API.
In order to better suit our application some parts of the FRED API were not matched identically. Most of the changes are added functionality such as geo-spatial queries and are detailed below with examples.

### Id and supplied id's for facilities.
The FRED API states that facilities can be added with a custom id field, however what that id field is called is a bit ambiguous. The only id field we allow and enforce is the `uuid` field. Please note that all queries for a specific site happen on that field. Unlike the FRED API, the only 24 character hex fields are permitted when submitting custom ids. This is true for bulk uploads as well. If an _id/id is passed in for an upload of any kind, it will be ignored. Neither of those fields are returned when querying facilities.

### Deletion
The FRED API allows for facilities to be removed, this is true in the Revisit API as well, however instead of being removed from the database, the facility is marked as deleted and only shown when requested in any endpoint with the `showDeleted` query parameter. Only users with the admin role can delete and request to see deleted facilities.

### Pagination and additional fields in the facilities json object.
When querying the Revisit endpoints you'll notice additional fields outside of the expected facilities array such as limit, offset and total. They are supplied for your convenience to help inform you of the available facilities in the database for that specific query. We have added a hard limit to the returned number of facilities, `limit=off` is equivalent to `limit=1000` in the Revisit API.

In addition to the `limit` and `offset` options specified in the FRED API, Revisit allows for a paginated style for facilities json object returns. We provide `per_page` and `page` options which match `limit` and `offset` in functionality. The limit, offset, and total fields in the returned facilities object are replaced with page, per_page and total_entries when using the paginated style.

## Geo-Spatial Queries
In addition to the FRED API methods, the Revisit API offers several geo-spatial querying options. This is useful in situations where you want to get a list of facilities within a certain distance of a specified coordinate pair, or find all of the facilities within a given region. 

Note: All query parameters available on the facilities endpoint (defined in the FRED specification) also work here. 

--
### /facilities.json?near=lat,lng[&rad=num&units=mi]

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

## History and Rollback queries

The Revisit API provides history for all facilities updated via the API. Specific facilities can be reverted, rolledback and viewed to see all changes done over time. These features can be accessed as additional query parameters to the facility site request.  

Note: Facilities added outside the API or facilities added via the bulk upload endpoint will not have their original state recorded. I.e version 0 == first update or first query to history.

--
### /facilities/uuid.json?history

Returns all versions of the specified facility.

#### Parameters

`history`: (required)

#### Examples

Get all updates to facility:

http://revisit.global/api/v0/facilities/542dafb5dc9d8f000045e374.json?history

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

## Full Text Search
All Revisit API endpoints that return a facilities json object allow for full text search.

### /facilities.json?search=searchTerm
### /facilities.json?near=lat,lng[&rad=num&units=mi]&search=searchTerm
### /facilities.json?within=nlat,wlng,slat,elng[&sector=type]&search=searchTerm

#### Parameters
`search`: (optional) Part of the name for facilities to return.

#### Examples
Get facilities that contain Brooklyn in their name

http://revisit.global/api/v0/facilities.json?search=Brooklyn

## Bulk uploads
The add facility endpoint allows for bulk uploads when specified. A JSON body containing a facilities json object similar the one returned is expected or a file must be posted containing a facilities json object. The endpoint returns a json object containing the number of facilities submitted, the number of facilities succesfully saved, and the number of facilities rejected due to colliding uuids, missing required fields and malformed format. Add the query parameter `debug` for a detailed error message for each failed facility.

### /facilities.json?bulk[&debug]

#### Parameters
`bulk`: (required)

`debug`: (optional)

#### POST parameters
`BODY`: (optional if file supplied) A facilities json object matching the facility object returned in the facilities.json GET endpoint. 

`FILE`: (optional if body posted) A facilities json object matching the facility object returned in the facilities.json GET endpoint

#### Examples

Posting a facilities json object with two facilities.

http://revisit.global/api/v0/facilities.json?bulk

> In post body:
```javascipt
{facilities:[
    {"name":'Etobicoke General', "properties": {"sector": "health"}},
    {"name":'SickKids Hospital', "properties": {"sector": "health"}}
]}
```

Posting a facilities json object with two facilities with custom id's and the debug flag set.

http://revisit.global/api/v0/facilities.json?bulk&debug

> In post body:
```javascipt
{facilities:[
    {"name":'Etobicoke General', "uuid": "12345678901234567890abcd", "properties": {"sector": "health"}},
    {"name":'SickKids Hospital', "uuid": "12345678901234567890abcd", "properties": {"sector": "health"}}
]}
```
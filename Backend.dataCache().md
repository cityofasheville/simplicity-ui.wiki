## if $stateParams.searchby == 'address' 
expect $stateParams.id to be a single civic address id

1. addGeoJsonForSearchToDataCache(civic address id): adds a property on the dataCache object called searchGeoJSON that contains the GeoJson of the features that a user is searching by, which in this case is a civic address id
2. queryDataCacheWithASingleId(civic address id): queries the dataCache table using a civic address id and builds a data cache object based on the results of the query, and returns the data cache object


## if $stateParams.searchby == 'street_name' 
expect $stateParams.id to be a comma separated list of centerline_ids (convert to array)

1. queryBackend(crossReferenceTable, {where : centerline_id in (centerline ids)}): Crossreference the centerline ids to get the civic address ids and pinnums along the road
2. build an array of civic address ids from cross reference table
3. build a map of pinnums to civic address ids
4. addGeoJsonForSearchToDataCache(array of centerline ids): adds a property on the dataCache object called searchGeoJSON that contains the GeoJson of the features that a user is searching by, which in this case is centerline ids
5. queryDataCacheWithAnArrayOfIds(array of civic address ids): queries the dataCache table using an array civic address ids and builds a data cache object based on the results of the query, duplicate crime and development points are removed, and returns the data cache object


## if $stateParams.searchby == 'owner_name' || 'pinnum' 
expect $stateParams.id to be a comma separated list of pinnums (for owners these are the pinnums of the properties owned by the owner
) (convert to array) 

1. queryBackend(crossReferenceTable, {where :  pinnum in (pinnums)}): Crossreference the pinnums to get the civic address ids for each pinnum
2. build an array of civic address ids from cross reference table
3. build a map of pinnums to civic address ids
4. addGeoJsonForSearchToDataCache(array of civic address ids): adds a property on the dataCache object called searchGeoJSON that contains the GeoJson of the features that a user is searching by, which in this case is the civic address ids associated with the properties owned by the owner or property associated with the pinnum
5. queryDataCacheWithAnArrayOfIds(array of civic address ids): queries the dataCache table using an array civic address ids and builds a data cache object based on the results of the query, duplicate crime and development points are removed, and returns the data cache object

## if $stateParams.searchby == 'neighborhood' 
expect $stateParams.id to be a neighborhood name

Neighborhoods don't use the data cache, since the neighborhood names are already in all the necessary tables

1. addGeoJsonForSearchToDataCache(array of centerline ids)
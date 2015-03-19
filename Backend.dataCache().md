## if $stateParams.searchby == 'address' 
expect $stateParams.id to be a single civic address id

1. addGeoJsonForSearchToDataCache(civic address id)
2. queryDataCacheWithASingleId(civic address id)


## if $stateParams.searchby == 'street_name' 
expect $stateParams.id to be a comma separated list of centerline_ids (convert to array)

1. queryBackend(crossReferenceTable, {where : centerline_id in (centerline ids)}): Crossreference the centerline ids to get the civic address ids and pinnums along the road
2. build an array of civic address ids from cross reference table
3. build a map of pinnums to civic address ids
4. addGeoJsonForSearchToDataCache(array of centerline ids)
5. queryDataCacheWithAnArrayOfIds(array of civic address ids)


## if $stateParams.searchby == 'owner_name' || 'pinnum' 
expect $stateParams.id to be a comma separated list of pinnums (for owners these are the pinnums of the properties owned by the owner
) (convert to array) 

1. queryBackend(crossReferenceTable, {where :  pinnum in (pinnums)}): Crossreference the pinnums to get the civic address ids for each pinnum
2. build an array of civic address ids from cross reference table
3. build a map of pinnums to civic address ids
4. addGeoJsonForSearchToDataCache(array of centerline ids)
5. queryDataCacheWithAnArrayOfIds(array of civic address ids)
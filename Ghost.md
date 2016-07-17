# API Documentation for Ghosts

## Create a new ghost

### Description
Creates a new ghost at the given latitude/longitude pair.  
A randomized, positive ID is returned (integer-size) which uniquely identifies the ghost.

### Request

#### Method
`POST`

#### Mapping
`/ghost`

#### Headers

| Field | Value(s) |
| --- | --- |
| Content-Type | application/json |

#### JSON body
```
{
	"latitude" : 12345.54321,
	"longitude" : 54321.12345
}
```

### Response

#### Codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Created new ghost successfully |
| `400 Bad Request` | Request body is incorrectly formed |
| `409 Conflict` | No further ghosts can be created |
| `500 Internal Server Error` | The server crapped itself |

#### JSON body
```
{
	"id" : 12345
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/ghost/post_new_ghost.sh)

## Delete a ghost

### Description
Removes a ghost permanently using its ID.

### Request

#### Method
`DELETE`

#### Mapping

`/ghost/{id}`

### Response

#### Codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Deleted ghost successfully |
| `404 Not Found` | No ghost with that ID exists |
| `500 Internal Server Error` | The server crapped itself |

#### JSON body
```
{
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/ghost/delete_ghost_by_id.sh)

## Get a Ghost's location

### Description
Returns the current location of the ghost (identified by its ID) as a latitude/longitude pair.

### Request

#### Method
`GET`

#### Mapping
`/ghost/{id}/location`

### Response

#### Codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Retrieved ghost's location successfully |
| `404 Not Found` | No ghost with that ID exists |
| `500 Internal Server Error` | The server crapped itself |

#### JSON body
```
{
	"id" : 12345,
	"location" : {
		"latitude" : 135.79,
		"longitude" : 246.80
	}
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/ghost/get_location_by_id.sh)

## Get all Ghosts' locations

### Description
Returns a list of all ghosts' IDs and locations, as latitude/longitude pairs.

### Request

#### Method
`GET`

#### Mapping
`/ghost/locations`

### Response

#### Codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Retrieved all ghosts' locations successfully |
| `500 Internal Server Error` | The server crapped itself |

#### JSON body
```
[
	{
		"id" : 11111,
		"location" : {
			"latitude" : 999.999,
			"longitude" : 888.888
		}
	},
	{
		"id" : 22222,
		"location" : {
			"latitude" : 777.777,
			"longitude" : 666.666
		}
	}
]
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/ghost/get_all_locations.sh)

## Set a Ghost's location

### Description
Updates the location of a ghost (identified by its ID) to a new latitude/longitude pair.

### Request

#### Method
`PUT`

#### Mapping
`/ghost/{id}/location`

#### Headers

| Field | Value(s) |
| --- | --- |
| Content-Type | application/json |

#### JSON body
```
{
	"latitude" : 12345.54321,
	"longitude" : 54321.12345
}
```

### Response

#### Codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Changed ghost's location successfully |
| `400 Bad Request` | Request body is incorrectly formed |
| `404 Not Found` | No ghost with that ID exists |
| `500 Internal Server Error` | The server crapped itself |

#### JSON body
```
{
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/ghost/put_ghost_location_by_id.sh)

# API Documentation for Ghosts

## Create a new Ghost

### Description
Creates a new Ghost at the given latitude/longitude pair.  
A randomized, positive ID is returned (integer-size) which uniquely identifies the Ghost.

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
| `200 OK` | Created new Ghost successfully |
| `400 Bad Request` | Request body is incorrectly formed |
| `409 Conflict` | No further Ghosts can be created |
| `500 Internal Server Error` | The server crapped itself |

#### JSON body
```
{
	"id" : 12345
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/ghost/post_new_ghost.sh)

## Delete a Ghost

### Description
Removes a Ghost permanently using its ID.

### Request

#### Method
`DELETE`

#### Mapping

`/ghost/{id}`

### Response

#### Codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Deleted Ghost successfully |
| `404 Not Found` | No Ghost with that ID exists |
| `500 Internal Server Error` | The server crapped itself |

#### JSON body
```
{
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/ghost/delete_ghost_by_id.sh)

## Get a Ghost's location

### Description
Returns the current location of the Ghost (identified by its ID) as a latitude/longitude pair.

### Request

#### Method
`GET`

#### Mapping
`/ghost/{id}/location`

### Response

#### Codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Retrieved Ghost's location successfully |
| `404 Not Found` | No Ghost with that ID exists |
| `500 Internal Server Error` | The server crapped itself |

#### JSON body
```
{
	"latitude" : 135.79,
	"longitude" : 246.80
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/ghost/get_location_by_id.sh)

## Get all Ghosts' locations

### Description
Returns a list of all Ghosts' IDs and locations, as latitude/longitude pairs.

### Request

#### Method
`GET`

#### Mapping
`/ghost/locations`

### Response

#### Codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Retrieved all Ghosts' locations successfully |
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

## Get a Ghost's state

### Description
Returns the current state of the Ghost (identified by its ID).

See the [possible states for a Ghost](https://github.com/pacmacro/pm-server/wiki/States).

### Request

#### Method
`GET`

#### Mapping
`/ghost/{id}/state`

### Response

#### Codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Retrieved Ghost's state successfully |
| `404 Not Found` | No Ghost with that ID exists |
| `500 Internal Server Error` | The server crapped itself |

#### JSON body
```
{
	"state" : "UNINITIALIZED"
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/ghost/get_ghost_state_by_id.sh)

## Get all Ghosts' states

### Description
Returns a list of all Ghosts' IDs and states.

See the [possible states for a Ghost](https://github.com/pacmacro/pm-server/wiki/States).

### Request

#### Method
`GET`

#### Mapping
`/ghost/states`

### Response

#### Codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Retrieved states of all Ghosts successfully |
| `500 Internal Server Error` | The server crapped itself |

#### JSON body
```
[
	{
		"id" : 11111,
		"state" : "ACTIVE"
	},
	{
		"id" : 22222,
		"state" : "CAPTURED"
	}
]
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/ghost/get_all_ghost_states.sh)

## Set a Ghost's location

### Description
Updates the location of a Ghost (identified by its ID) to a new latitude/longitude pair.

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
| `200 OK` | Changed Ghost's location successfully |
| `400 Bad Request` | Request body is incorrectly formed |
| `404 Not Found` | No Ghost with that ID exists |
| `500 Internal Server Error` | The server crapped itself |

#### JSON body
```
{
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/ghost/put_ghost_location_by_id.sh)

## Set a Ghost's state

### Description
Updates the state of a Ghost (identified by its ID) to a new latitude/longitude pair.

See the [possible states for a Ghost](https://github.com/pacmacro/pm-server/wiki/States).

### Request

#### Method
`PUT`

#### Mapping
`/ghost/{id}/state`

#### Headers

| Field | Value(s) |
| --- | --- |
| Content-Type | application/json |

#### JSON body
```
{
    "state" : "READY"
}
```

### Response

#### Codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Changed Ghost's location successfully |
| `400 Bad Request` | Request body is incorrectly formed |
| | The given state was invalid or illegal |
| `404 Not Found` | No Ghost with that ID exists |
| `500 Internal Server Error` | The server crapped itself |

#### JSON body
```
{
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/ghost/put_ghost_state_by_id.sh)
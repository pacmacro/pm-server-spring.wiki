# API Documentation for Pacman

## Create a new Pacman

### Description
Creates a new Pacman at the given latitude/longitude pair.  
A Pacman must not yet exist; if it does, then the `DELETE` method must be called first.

### Request

#### Method
`POST`

#### Mapping
`/pacman`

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
| `200 OK` | Created new Pacman successfully |
| `400 Bad Request` | Request body is incorrectly formed |
| `409 Conflict` | A Pacman already exists |
| `500 Internal Server Error` | The server crapped itself |

#### JSON body
```
{
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/pacman/post_new_pacman.sh)

## Delete the Pacman

### Description
Deletes the current Pacman.  
A Pacman must currently exist.

### Request

#### Method
`DELETE`

#### Mapping
`/pacman`

### Response

#### Codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Deleted the Pacman successfully |
| `404 Not Found` | No Pacman exists |
| `500 Internal Server Error` | The server crapped itself |

#### JSON body
```
{
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/pacman/delete_pacman.sh)

## Get the Pacman's location

### Description
Retrieves the location of the Pacman.  
A Pacman must currently exist.

### Request

#### Method
`GET`

#### Mapping
`/pacman/location`

### Response

#### Codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Retrieved the location of the Pacman successfully |
| `404 Not Found` | No Pacman exists |
| `500 Internal Server Error` | The server crapped itself |

#### JSON body
```
{
    "latitude" : 123.45,
    "longitude" : 543.21
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/pacman/get_pacman_location.sh)

## Get the Pacman's state

### Description
Returns the current state of the Pacman.  
A Pacman must currently exist.

See the [possible states for a Pacman](https://github.com/pacmacro/pm-server/wiki/States).

### Request

#### Method
`GET`

#### Mapping
`/pacman/state`

### Response

#### Codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Retrieved the state of the Pacman successfully |
| `404 Not Found` | No Pacman exists |
| `500 Internal Server Error` | The server crapped itself |

#### JSON body
```
{
	"state" : "READY"
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/pacman/get_pacman_state.sh)

## Set the Pacman's location

### Description
Updates the location of the Pacman.  
A Pacman must currently exist.

### Request

#### Method
`PUT`

#### Mapping
`/pacman/location`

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
| `200 OK` | Updated the location of the Pacman successfully |
| `400 Bad Request` | Request body is incorrectly formed |
| `404 Not Found` | No Pacman exists |
| `500 Internal Server Error` | The server crapped itself |

#### JSON body
```
{
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/pacman/put_pacman_location.sh)

## Set the Pacman's state

### Description
Updates the state of the Pacman.  
A Pacman must currently exist.

See the [possible states for a Pacman](https://github.com/pacmacro/pm-server/wiki/States).

### Request

#### Method
`PUT`

#### Mapping
`/pacman/state`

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
| `200 OK` | Updated the state of the Pacman successfully |
| `400 Bad Request` | Request body is incorrectly formed |
| | The given state was invalid |
| `404 Not Found` | No Pacman exists |
| `500 Internal Server Error` | The server crapped itself |

#### JSON body
```
{
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/pacman/put_pacman_state.sh)
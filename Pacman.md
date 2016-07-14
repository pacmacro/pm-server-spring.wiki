# API Documentation for Pacman

## Create a new Pacman

### Description
Creates a new Pacman at the given latitude/longitude pair.  
A Pacman must not yet exist; if it does, then the `DELETE` method must be called first.

### Method
`POST`

### Mapping
`/pacman`

### Request headers

| Field | Value(s) |
| --- | --- |
| Content-Type | application/json |

### Request body
```
{
	"latitude" : 12345.54321,
	"longitude" : 54321.12345
}
```

### Response codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Created new Pacman successfully |
| `400 Bad Request` | Request body is incorrectly formed |
| `409 Conflict` | A Pacman already exists |
| `500 Internal Server Error` | The server crapped itself |

### Response body
```
{
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/pacman/post_new_pacman.sh)

## Delete the Pacman

### Description
Deletes the current Pacman.  
A Pacman must currently exist.

### Method
`DELETE`

### Mapping
`/pacman`

### Response codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Deleted the Pacman successfully |
| `404 Not Found` | No Pacman exists |
| `500 Internal Server Error` | The server crapped itself |

### Response body
```
{
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/pacman/delete_pacman.sh)

## Get the Pacman's location

### Description
Retrieves the location of the Pacman.  
A Pacman must currently exist.

### Method
`GET`

### Mapping
`/pacman/location`

### Response codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Retrieved the location of the Pacman successfully |
| `404 Not Found` | No Pacman exists |
| `500 Internal Server Error` | The server crapped itself |

### Response body
```
{
    "latitude" : 123.45,
    "longitude" : 543.21
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/pacman/get_pacman_location.sh)

## Set the Pacman's location

### Description
Updates the location of the Pacman.  
A Pacman must currently exist.

### Method
`PUT`

### Mapping
`/pacman/location`

### Request headers

| Field | Value(s) |
| --- | --- |
| Content-Type | application/json |

### Request body
```
{
	"latitude" : 12345.54321,
	"longitude" : 54321.12345
}
```

### Response codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Updated the location of the Pacman successfully |
| `400 Bad Request` | Request body is incorrectly formed |
| `404 Not Found` | No Pacman exists |
| `500 Internal Server Error` | The server crapped itself |

### Response body
```
{
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/pacman/put_pacman_location.sh)
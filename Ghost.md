# Create a new ghost

Method: `POST`

Mapping: `/ghost/{latitude}/{longitude}`

Response codes:

| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Created new ghost successfully |
| `500 Internal Server Error` | No further ghosts can be created |
| | The server crapped itself |

Response body:
```
{
	"id" : 12345
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/ghost/post_new_ghost.sh)

# Delete a ghost

Method: `DELETE`

Mapping: `/ghost/{id}`

Response codes:

| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Deleted ghost successfully |
| `404 Not Found` | No ghost with that ID exists |
| `500 Internal Server Error` | The server crapped itself |

Response body:
```
{
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/ghost/delete_ghost_by_id.sh)

# Set ghost location

Method: `PUT`

Mapping: `/ghost/{id}/{latitude}/{longitude}`

Response codes:

| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Changed ghost's location successfully |
| `404 Not Found` | No ghost with that ID exists |
| `500 Internal Server Error` | The server crapped itself |

Response body:
```
{
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/ghost/put_location_by_id.sh)

# Get ghost location

Method: `GET`

Mapping: `/ghost/{id}/location`

Response codes:

| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Retrieved ghost's location successfully |
| `404 Not Found` | No ghost with that ID exists |
| `500 Internal Server Error` | The server crapped itself |

Response body:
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

# Get all ghost locations

Method: `GET`

Mapping: `/ghost/locations`

Response codes:

| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Retrieved all ghosts' locations successfully |
| `500 Internal Server Error` | The server crapped itself |

Response body:
```
{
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
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/ghost/get_all_locations.sh)
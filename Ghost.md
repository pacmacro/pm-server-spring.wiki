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
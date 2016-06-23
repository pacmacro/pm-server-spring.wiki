# API Documentation for Pacman (Not Yet Implemented)

## Create a new Pacman

### Description
Creates a new Pacman at the given latitude/longitude pair.  
A Pacman must not yet exist; if it does, then the `DELETE` method must be called first.

### Method
`POST`

### Mapping
`/pacman/{latitude}/{longitude}`

### Response codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Created new Pacman successfully |
| `409 Conflict` | A Pacman already exists |
| `500 Internal Server Error` | The server crapped itself |

### Response body
```
{
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/pacman/post_new_pacman.sh)

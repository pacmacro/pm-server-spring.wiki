# API Documentation for the Home Page

## Get the home page

### Description
Retrieves the Pac Macro home page.

### Method
`GET`

### Mapping
`/`

### Response codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Response was created |
| `500 Internal Server Error` | The server crapped itself |

### Response body
```
{
	"Welcome to the Pac Macro server!"
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/home/get_home.sh)
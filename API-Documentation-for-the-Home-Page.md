# API Documentation for the Home Page

## Get the home page

### Description
Returns the Pac Macro home page.

### Request

#### Method
`GET`

#### Mapping
`/`

### Response

### Codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Retrieved the home page succesfully |
| `500 Internal Server Error` | The server crapped itself |

### JSON body
```
{
	"Welcome to the Pac Macro server!"
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/home/get_home.sh)
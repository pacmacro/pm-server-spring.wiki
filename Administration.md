# API Documentation for Game Administration

These endpoints should be used sparingly and not for generic game control as they bypass standard game flow to manually manipulate the game information.

## Reset All Pacdots

### Description
Resets all pacdots to uneaten status.

This operation is idempotent (i.e. sending this request multiple times will yield the same result).

### Request

#### Method
`POST`

#### Mapping
`/admin/pacdots/reset`

### Response

#### Codes
| HTTP Status Code | Meanings |
| --- | --- |
| `201 Created` | Reset all pacdots successfully |
| `500 Internal Server Error` | The server crapped itself |

#### JSON body
```
{
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/admin/post_reset_pacdots.sh)
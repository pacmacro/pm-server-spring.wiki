# API Documentation for Gamestate

## Get Game Score

### Description

Retrieves the current game score.

* An eaten Pacdot is worth 10 points.
* An eaten Powerdot is worth 50 points.
* An eaten Ghost is worth 50 points.

### Request

#### Method
`GET`

#### Mapping

`/gamestate/score`

### Response

#### Codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Retrieved game score succesfully |
| `500 Internal Server Error` | An error occurred which could not be resolved |

#### JSON body
```
{
	"score" : 60
}
```

[Example cURL call](https://github.com/pacmacro/pm-server/blob/master/api-calls/gamestate/get_game_score.sh)
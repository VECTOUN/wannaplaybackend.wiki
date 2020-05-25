## Basics
The base URL of the backend is located at https://bubununa.cz/wp/api

### Authentication
All requests have to contain an `Authorization` header with an access token.
They also have to contain a `WP-UserExtSource` header, which indicates the OAuth source. For now, supported are `facebook` and `google`.

Example headers:
```
Authorization: Bearer {token}
WP-ExtSource: facebook
```

## Users controller

### GET `/logged-user`
Gets information about logged user.

Example response:
```
{
  "id": 1,
  "nick": "era 1",
  "externalId": "101292098197508",
  "externalSource": "facebook"
}
```

### PUT `/user`
Creates a new user and returns its id.

Example body:
```
{
  "nick": "example nick"
}
```
Example response:
```
1
```

### GET `/user-exists`
Checks if the user of the currently authenticated user exists.

Example response:
```
true
```

### GET `/user/{id}/owned-parties`

Returns parties owned by the given user.

Example response:
```
[{
    "id": 2,
    "name": "skupinka",
    "members": [
        {
            "id": 1,
            "nick": "era 1"
        }
    ],
    "owner": {
        "id": 1,
        "nick": "era 1"
    }
}]
```


### GET `/user/{id}/member-parties`

Returns parties where the given user is a member.

Example response:
```
[{
    "id": 2,
    "name": "skupinka",
    "members": [
        {
            "id": 1,
            "nick": "era 1"
        }
    ],
    "owner": {
        "id": 1,
        "nick": "era 1"
    }
}]
```

### GET `/user/{id}/parties`

Returns all member parties.

Example response:
```
[{
    "id": 2,
    "name": "skupinka",
    "members": [
        {
            "id": 1,
            "nick": "era 1"
        }
    ],
    "owner": {
        "id": 1,
        "nick": "era 1"
    }
}]
```

### GET `/user/{id}/events`
Get a list of all events that are happening in the future and the given user is participating in them.


## Party controller

### GET `/party/{id}`
Finds a party by id.

Example response:
```
{
    "id": 2,
    "name": "skupinka",
    "members": [
        {
            "id": 1,
            "nick": "era 1"
        }
    ],
    "owner": {
        "id": 1,
        "nick": "era 1"
    }
}
```

### PUT `/party`
Creates party and returns its id.

Example body:
```
{
  "name": "Best party"
}
```
Example response:
```
2
```

### POST `/party/{id}/join`
Join the authenticated user to the specified party.

### POST `/party/{id}/leave`
Leaves the authenticated user from the specified party.

## Event controller

### GET `/event/{id}`
Finds event by its id.

Example response:
```
  {
    "id": 9,
    "name": "event usera 1",
    "description": "popis",
    "capacity": null,
    "dateTime": "2020-03-31T16:54:07+0100",
    "owner": {
      "id": 6,
      "nick": "era 1"
    },
    "party": {
      "id": 7,
      "name": "era 1"
    },
    "participants": [
      {
        "id": 6,
        "nick": "era 1"
      }
    ]
  }
```

### PUT `/event`
Creates a new event and returns its id.

Example body:
```
{
  "name": "Example name",
  "description": "example description",
  "partyId": "2",
  "capacity": "5", // can be null if unlimited
  "dateTime": "2020-03-30T16:54:03+0100"
}
```
Example response:
```
4
```

### POST `/event/{id}/join`
Joins the authenticated user to the specified event. The user has to be a member of the party that has created this event.

### POST `/event/{id}/leave`
Leaves the authenticated user from the specified event.

### GET `/future-events`
Get a list of all events that are happening in the future and belong to some of the authenticated user's party.

Example response:
```
[
  {
    "id": 9,
    "name": "event usera 1",
    "description": "popis",
    "capacity": null,
    "dateTime": "2020-03-31T16:54:30+0100",
    "owner": {
      "id": 6,
      "nick": "era 1"
    },
    "party": {
      "id": 7,
      "name": "era 1"
    },
    "participants": [
      {
        "id": 6,
        "nick": "era 1"
      }
    ]
  }
]
```
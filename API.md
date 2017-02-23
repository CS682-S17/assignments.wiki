## Web Server API

####`/api/channels.history`

Retrieves a history of all messages for a channel. 

- `GET`
  * `channel` - required, specifies id of channel

Response format
```json
{
  "success": true,
  "messages": [
       { 
          "text": "message1", "id": "message1id"
       },
       {
          "text": "message2", "id": "message2id"
       }
  ]
}
```

####`/api/channels.star`

Retrieves the starred messages for a channel. 

- `GET`
  * `channel` - required, specifies id of channel

Response format
```json
{
  "success": true,
  "messages": [
       { 
          "text": "message1", "id": "message1id"
       },
       {
          "text": "message2", "id": "message2id"
       }
  ]
}
```

####`/api/chat.postMessage`

Posts a new message to a given channel.
- `GET`
  * `channel` - required, specifies id of channel
  * `text` - required, message to add to channel

Response format
```json
{
  "success": true,
  "id": "messageid"
}
```

####`/api/message.star`

Stars a message.
- `GET`
  * `messageid` - required, specifies id of message to star

Response format
```json
{
  "success": true
}
```

## Data Server API

####`/api/chat.postMessage`

Posts a new message to a given channel.
- `GET`
  * `channel` - required, specifies id of channel
  * `text` - required, message to add to channel

Response format
```json
{
  "success": true,
  "id": "messageid"
}
```

####`/api/channels.history`

Retrieves a history of all messages for a channel. 

- `GET`
  * `channel` - required, specifies id of channel

Response format
```json
{
  "success": true,
  "messages": [
       { 
          "text": "message1", "id": "message1id"
       },
       {
          "text": "message2", "id": "message2id"
       }
  ]
}
```

####`/api/message.star`

Stars a message.
- `GET`
  * `messageid` - required, specifies id of message to star

Response format
```json
{
  "success": true
}
```

####`/api/channels.star`

Retrieves the starred messages for a channel. If the version is up to date the response will *not* include the "messages" key.

- `GET`
  * `channel` - required, specifies id of channel
  * `version` - required

Response format
```json
{
  "success": true,
  "version": "123",
  "messages": [
       { 
          "text": "message1", "id": "message1id"
       },
       {
          "text": "message2", "id": "message2id"
       }
  ]
}
```

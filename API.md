## Web Server API

####`/api/channels.history`

Retrieves a history of all messages for a channel. Optional to implement the API to support an overloaded API that also allows retrieval of starred messages using the same API.

- `GET`
  * `channel` - required, specifies id of channel
  * `star` - optional, true if response should be only starred messages in channel

Response format
```json
{
  "success":[true/false]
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

Retrieves the starred messages for a channel. Must be implemented if starred option for `/api/channels.history` is not supported.
- `GET`
  * `channel` - required, specifies id of channel

####`/api/chat.postMessage`

Posts a new message to a given channel.
- `GET`
  * `channel` - required, specifies id of channel
  * `text` - required, message to add to channel

####`/api/message.star`

Stars a message.
GET
- `GET`
  * `channel` - required, specifies id of channel
  * `messageid` - required, specifies id of message to star

## Data Server API

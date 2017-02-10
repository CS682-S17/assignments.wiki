## Web Server API

GET
/api/channels.history
-required channel=id
-optional star=[t/f]
{
  "success":t/f
  "messages": [
       { 
          "text": "xxx", "id": "111"
       },
       {
          "text": "yyy", "id": "222"
       }
  ]
}



GET
/api/channels.star
-required channel=id

GET
/api/chat.postMessage
-required channel=id
-required text=msg

GET
/api/message.star
-required channel=id
-required messageid=id

## Data Server API

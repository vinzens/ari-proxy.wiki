All JSON Objects listed below are from ARI Proxy log and represent the connection from and to Kafka Message Broker. It does not show the communication between Asterisk and It's ARI Connected Application. However, part of the JSON ARI-Proxy body is the same since the ARI-Proxy does not manipulate the ARI Communication between a Call controller and the Asterisk.

## StasisStart
```
{
   "resourceId" : "1548072265.0",
   "commandsTopic" : "trunking-commands-000000000001",
   "commandId" : null,
   "type" : "STASIS_START",
   "payload" : {
      "asterisk_id" : "02:42:ac:14:00:03",
      "args" : [],
      "timestamp" : "2019-01-21T13:04:25.432+0100",
      "type" : "StasisStart",
      "channel" : {
         "accountcode" : "",
         "channelvars" : {
            "SOME_VARS" : "some_content"
         },
         "creationtime" : "2019-01-21T13:04:25.429+0100",
         "connected" : {
            "name" : "",
            "number" : ""
         },
         "state" : "Ring",
         "name" : "PJSIP/asterisk-00000000",
         "language" : "en",
         "id" : "1548072265.0",
         "dialplan" : {
            "exten" : "101",
            "priority" : 2,
            "context" : "default"
         },
         "caller" : {
            "name" : "Lindsey Freddie",
            "number" : "100"
         }
      },
      "application" : "trunking"
   }
}
```
As you can see, the "payload" content is passed through from Asterisk. There has been no modification.

## Command Channels/create (staged)
```
{
   "commandId" : "unique-ID-for-this-command",
   "resourceId" : "1548072265.0",
   "ariCommand" : {
      "method" : "POST",
      "url" : "/channels/create",
      "body" : {
         "channelId" : "580a3d59-e94a-4dd3-90df-0147b1a25274",
         "callerId" : "00100",
         "endpoint" : "PJSIP/00101@server",
         "app" : "trunking"
      }
   }
}
```
the **ariCommand** is Posted as it is to the Asterisk. CommandId is added to the response which gets published on the Kafka and is needed to correlate the Response to it's Request (it becomes more difficult if there are more the one Requests pending)
the **resourceId** in this case is a channel id of a call published by the Asterisk on which this call gets created (Alice calls Bob scenario). It is the resource Id from the first ever seen Event from Asterisk and it is used as key to find the locally stored routing key for the kafka. Please have a look into the ARI README.md for clarification

## Command Response
```
{
   "resourceId" : "1548072265.0",
   "commandsTopic" : "trunking-commands-000000000001",
   "type" : "RESPONSE",
   "commandId" : "unique-ID-for-this-command",
   "payload" : {
      "body" : {
         "dialplan" : {
            "context" : "outgoing",
            "priority" : 1,
            "exten" : "s"
         },
         "language" : "en",
         "channelvars" : {
            "SOME_VARS" : "some_content"
         },
         "state" : "Down",
         "creationtime" : "2019-01-21T13:04:26.730+0100",
         "id" : "580a3d59-e94a-4dd3-90df-0147b1a25274",
         "caller" : {
            "number" : "",
            "name" : ""
         },
         "connected" : {
            "number" : "",
            "name" : ""
         },
         "name" : "PJSIP/server-00000001",
         "accountcode" : ""
      },
      "status_code" : 200
   }
}

```
This is the response to the _channels/create_ above.
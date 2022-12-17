## Event "CREATED":

An example of JSON sent when a new message is received for a user:

```json
{
  "action": "CREATED",
  "chatId": 3,
  "message": {
    "text": "Hello world!",
    "id": 33,
    "type": "TEXT",
    "sender": "TARGET",
    "createAt": "2022-12-17 16:10:00",
    "updateAt": "2022-12-17 16:10:00",
    "isRead": false
  }
}
```

## Event "UPDATED":

An example of JSON sent when you receive an update on a message:

```json
{
  "action": "UPDATED",
  "chatId": 3,
  "message": {
    "text": "Hello hell!",
    "id": 33,
    "type": "TEXT",
    "sender": "TARGET",
    "createAt": "2022-12-17 16:10:00",
    "updateAt": "2022-12-17 16:17:00",
    "isRead": false
  }
}
```

## Event "DELETED":

Example JSON sent when deleting a message:

```json
{
  "action": "DELETED",
  "chatId": 3,
  "messageId": 33
}
```
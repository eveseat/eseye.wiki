![SeAT](http://i.imgur.com/aPPOxSK.png)
# Open a New Mail Window in the EVE Client
Yep. ESI allows you to do this! :D

This article aims to show you how to structure your Eseye call to achieve this!

## the swagger definition
On the EVE Swagger Interface, the endpoint to open a prepared email in the EVE Client is defined here: [https://esi.tech.ccp.is/latest/#!/User_Interface/post_ui_openwindow_newmail](https://esi.tech.ccp.is/latest/#!/User_Interface/post_ui_openwindow_newmail). The endpoint itself is described as a `POST` method to `/ui/openwindow/newmail/` with the following json payload being accepted:

```json
{
  "body": "string",
  "recipients": [
    0
  ],
  "subject": "string",
  "to_corp_or_alliance_id": 0,
  "to_mailing_list_id": 0
}
```
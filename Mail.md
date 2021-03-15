The Mail API supports the following Services and normalizes your interactions.

- Gmail
- Outlook

### Setup
```
const mailService = Integrations.use("Microsoft"|"Google")
```

## Objects
* [`Message`](https://github.com/getamna/integrations/blob/ea4c11d70e8e62b3ec08cb06ad81495a7f171c7e/connectors/src/services/mail/index.ts#L5)
* `DraftMessage` Same as message, without an id
* [`EmailContact`](https://github.com/getamna/integrations/blob/ea4c11d70e8e62b3ec08cb06ad81495a7f171c7e/connectors/src/services/mail/index.ts#L25)
* [`Thread`](https://github.com/getamna/integrations/blob/ea4c11d70e8e62b3ec08cb06ad81495a7f171c7e/connectors/src/services/mail/index.ts#L30)
* [`SearchMessage`](https://github.com/getamna/integrations/blob/ea4c11d70e8e62b3ec08cb06ad81495a7f171c7e/connectors/src/services/mail/index.ts#L35)

## Methods
* `mailService.sendMail(msg: DraftMessage): string`

Used to send an email
| Parameter  | Description |
| ----------- | ----------- |
| msg | DraftMessage object to send   |

* `mailService.saveDraft(msg: DraftMessage): boolean`

Used to save a draft of an email
| Parameter  | Description |
| ----------- | ----------- |
| msg  | DraftMessage object to save   |

* `mailService.getMessageById(id:string): Message`

Used to get specific email
| Parameter  | Description |
| ----------- | ----------- |
| id  | id of the email   |

* `mailService.searchMail(query: string, maxLimit: number): Message[]`

Used to search for a specific email by query
| Parameter  | Description |
| ----------- | ----------- |
| query  | query to search   |
| maxLimit | max number of result |

**Outlook Notes**
- The body has to be in HTML format

`mailService.deleteMail(msg:string, handleMail:)`

**Gmail Notes**
- The body has to be formatted as HTML Notes


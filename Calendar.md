The Calendar API supports the following Services and normalizes your interactions.

- Google Calendar
- Outlook Calendar

### Setup
```
const calendarService = Integrations.getCalendarService("Microsoft" as CalendarServiceType) //"Google"
```

## Objects
* [`CalendarEvent`](https://github.com/getamna/integrations/blob/b85d61ac0c6fc41d01661f565969487bd4e4088d/services/calendar/index.d.ts#L4)
* `CreateEvent` - same as CalendarEvent without ID, and type, isOnlineMeeting, onlineMeetingProvider field added 
* [`UpdateEvent`](https://github.com/getamna/integrations/blob/b85d61ac0c6fc41d01661f565969487bd4e4088d/services/calendar/index.d.ts#L33)
* [`EventAttendee`](https://github.com/getamna/integrations/blob/b85d61ac0c6fc41d01661f565969487bd4e4088d/services/calendar/index.d.ts#L38)
* [`AttendeeResponse`](https://github.com/getamna/integrations/blob/b85d61ac0c6fc41d01661f565969487bd4e4088d/services/calendar/index.d.ts#L43)

## Notes
**Recurring Events**
- To represent a recurrence, we use [RFC recurrence](https://tools.ietf.org/html/rfc5545) and return it as a string. You can use the `rrule` library to parse the string and handle the recurrence. 


**Outlook**
- When creating an online event, onlineMeetingProvider is required

**Gmail**
- The URL is sufficient for online meeting as location


## Methods
`calendarService.createEvent(event: CreateEvent): string`

Used to create an Event
| Parameter  | Description |
| ---------- | ----------- |
| event       | Event object to create    |


`calendarService.updateEvent(event: updateEvent): boolean`

Used to update an Event
| Parameter  | Description |
| ---------- | ----------- |
| updateEvent      | Event object with updated fields    |


`calendarService.getEventById(id:string): CalendarEvent`

Used to get a specific Event
| Parameter  | Description |
| ---------- | ----------- |
| id     | id of the event    |

`calendarService.getEventFromRange(startDate: Date, endDate: Date, singleInstance: boolean): CalendarEvent[]`

Used to get a specific Event
| Parameter  | Description |
| ---------- | ----------- |
| startDate     | Date to start search   |
| endDate | Date to end search |
| singleInstance | if recurring events should show up as single events rather than one instance|


`calendarService.deleteEvent(id:string): boolean`

Used to cancel the Event
| Parameter  | Description |
| ---------- | ----------- |
| id     | id of the event    |





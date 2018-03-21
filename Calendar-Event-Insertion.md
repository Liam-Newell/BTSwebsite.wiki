# Calendar Event Insertion
This wiki page is created to take note of how the insertion of the event works.  
By experimenting with Google's API explorer, the functionality of the function has been clarified.  

## Requesting to Insert Event
The code block below shows what Google API needs to insert an event on the calendar.  
A POST URL is needed to be implemented, and it must include the calendar ID and the API key provided by Google. Optional attributes that can be implemented as part of a post request can be **maxAttendees, sendNotifications, and supportsAttachments**. Once the POST request has been implemented, a request body must be implemented. For this request to be executed properly, the body must implement a start and end dates. The title of the event (summary) and other attributes are considered optional. To add a time to the event, dateTime attribute must be implemented, and it requires a date and time as a string.  

More information about the insert function can be found here[here](https://developers.google.com/calendar/v3/reference/events/insert).  
API Explorer that shows how the insert function works can be found [here](https://developers.google.com/apis-explorer/?hl=en_US#p/calendar/v3/calendar.events.insert?calendarId=eskmblui7diket7q64ms95cv58%2540group.calendar.google.com&_h=3&resource=%257B%250A++%2522end%2522%253A+%250A++%257B%250A++++%2522date%2522%253A+%25222018-04-01%2522%250A++%257D%252C%250A++%2522start%2522%253A+%250A++%257B%250A++++%2522date%2522%253A+%25222018-04-01%2522%250A++%257D%252C%250A++%2522summary%2522%253A+%2522Easter%2522%250A%257D&)
```javascript
POST https://www.googleapis.com/calendar/v3/calendars/eskmblui7diket7q64ms95cv58%40group.calendar.google.com/events?key={YOUR_API_KEY}
 
{
 "end": {
  "date": "2018-04-01" //date must be strictly written in this format
 },
 "start": {
  "date": "2018-04-01"
 },
 "summary": "Easter" //Title of the event
}
```
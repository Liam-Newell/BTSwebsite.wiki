# Calendar Feature Integration Using Google API
## Background
The Calendar Feature is now functional because of Google's API. This web application is synced with a Google calendar dedicated for this web application alone. This app contains a unique code (coded in a javascript file) that allows the usage of Google's API.  
The problem that we encountered is the lack of integration of this calendar with Google's API.  
This wiki page will list the solutions to ensure that the features of this calendar will integrate well with Google's API.
## Possible Solution
A possible solution to solve the problem of lacking integration to the rest of the system is by having a local entry to the database and an entry to Google Calendar. These two entries must be in sync to ensure data integrity, and it must follow the CRUD method at the same time.    

This local event entry on the database will allow the ability for parents to sign up their children for events by storing the events objectID in to the child's events attribute in the database. Therefore, that child will be signed up.

The entry that will be sent to Google will allow the storage of event details, and also allow the end users to see the details of that particular event.

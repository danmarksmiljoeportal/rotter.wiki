_this page contains overview of -- what datetime fields exist -- examples logic for handling date fields that are using datetime data type -- how to handle timezone and how to use UTC_

## Date and Time Fields
For now, we only need to consider the date part of the datetime value for the list field below when creating certain items:
- RatOccurrence
  - NotifiedDate
  - CompletedDate
  - FollowUpDates
  - PoisonUsed.Date
  - PoisonReturned.Date
  - LatestExtermination
- SecurityScheme
  - StartDate
  - ExpiryDate
  - PropertyInspection ??

That means you only need to send us a date, as described in the Swagger documentation at https://rotte.udv.miljoeportal.dk/api/swagger.
For example: 
- "completedDate": "2024-11-26"

## Note
- That is the date you want to display, and we don't consider the timezone or any other factors. Please don't convert the time from your timezone to UTC, as it will cause a date mismatch in the Rotte system.
- Current version of Rotte system
  - We still accept the DateTime value and return the exact time you provided to us in the api get request.
    - "completedDate": "2024-11-26T00:00:00"
    - "completedDate": "2024-11-26T01:00:00Z"
    - "completedDate": "2024-11-26T02:00:00.000Z"
- Next version of Rotte system (in 3-6 months)
  - Request of api post still accept the datetime value (format above) but will remove the time part of datetime value 
  - Api get will return only date part of datetime
    - "completedDate": "2024-11-26"
  - Filter of api get still receive datetime value but will remove the time part of datetime value 
    - notifiedDateFrom
    - notifiedDateTo
    - completedDateFrom
    - completedDateTo
    - startDateFrom
    - startDateTo
    - expiryDateTo
    - expiryDateFrom
  
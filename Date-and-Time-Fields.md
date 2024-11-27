## Date and Time Fields
There are many fields in the system, where the concept of a date does not involve any specific time of day and where the date will be the same regardless of timezone in which the date is referred to. For historical reasons, we have continued referring to these dates with a complete date and time reference including a timezone, but in the code we only care about the date part.

In other words, the following datetime stample will all mean "2024-11-27"
* '2024-11-27T03:44:12.539Z'
* '2024-11-27T00:44:12.539 CET'
* '2024-11-27T23:44:12.539 ETC'
Whatever comes after the date is ignored.

For now, we only need to consider the date part of the datetime value for the following attributes in the REST API:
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
  - PropertyInspection

Technical notes:
- for a future version we will consider only receiving and sending the date part for these attributes. For now, developers will have to handle the above logic in their code.
    - Request of api post still accept the datetime value (format above) but will remove the time part of datetime value 
    - Api get will return only date part of datetime fx "completedDate": "2024-11-26"
- even if we return in output objects a time part, this part should be ignored. It is simply a relic from older versions of the system. Until then, we still accept the DateTime value and return the exact time you provided to us in the api get request.
    - "completedDate": "2024-11-26T00:00:00"
    - "completedDate": "2024-11-26T01:00:00Z"
    - "completedDate": "2024-11-26T02:00:00.000Z"
- it the date you want to display, and we don't consider the timezone or any other factors; so don't convert the date from fx Danish timezone to UTC as it will cause the date to be misunderstood.

Considerations for a future version:
- Request of api still accept the datetime value (format above) but will remove the time part of datetime value
    - Example:
      Api POST `RatOccurrence` with request
      ```
      {
        ...
            "notifiedDate": "2024-11-26T05:00:00Z", 
            "completedDate": "2024-11-26T01:12:00.000Z", 
        ...
      }
      ```
      Will become the object below in our system
      ```
      {
        ...
            "notifiedDate": "2024-11-26", 
            "completedDate": "2024-11-26", 
        ...
      }
      ```
      The api GET `RatOccurrence/{id}` will return 
       ```
      {
        ...
            "notifiedDate": "2024-11-26T00:00:00Z", 
            "completedDate": "2024-11-26T00:00:00Z", 
        ...
      }
      ```

  - List API Impact
    - Api POST `RatOccurrence` and PUT `RatOccurrence/{id}` 
      - NotifiedDate
      - CompletedDate
      - FollowUpDates
      - PoisonUsed.Date
      - PoisonReturned.Date
    - Api POST `RatOccurrence/Search`
      - NotifiedDateFrom
      - NotifiedDateTo
      - CompletedDateFrom
      - CompletedDateTo
    - Api POST `SecurityScheme` and PUT `SecurityScheme/{id}`
      - StartDate
      - ExpiryDate
      - PropertyInspection
    - Api POST `SecurityScheme/Mass`
      - StartDate
      - ExpiryDate
      - PropertyInspection
    - Api PUT `SecurityScheme/Mass`
      - ExpiryDate
    - Api GET `SecurityScheme`
      - StartDateFrom
      - StartDateTo
      - ExpiryDateFrom
      - ExpiryDateTo
  
The following guide presents an introduction to how we expect a system, managing the rat occurrence data for municipalities, will integrate with the Rotte REST API. Throughout the page we will refer to methods in the API. Each of these methods will have been more thoroughly documented on swagger. You can find links to swagger pages on the [home page](https://github.com/danmarksmiljoeportal/rotter/wiki/). The following page will be presented in English. As the system in the past was developed using Danish terms, we have created a [glossary](https://github.com/danmarksmiljoeportal/rotter/wiki/Glossary) you can reference when in doubt.

The guideline is quite simplified. There are many more methods exposed that you may use, so the following are just a review of the most important ones.

# Main Data Objects

Systems mainly just need to worry about three main object types, namely Rat Occurrences, Security Schemes, and Visits to regulated properties.

Rat Occurrences are registrations that cover the entire process of being informed about an observation of a rat, the property information, the follow-up activities, the extermination efforts, and the completion of the efforts. 

Security Schemes contain information about the contracts between Extermination Companies and households for the recurring rat extermination support.

Visits to regulated properties are simple objects consisting of a date, an address, and the outcome of the visit.

Municipalities responsible for creating and updating Rat Occurrences, must currently complete the processing of these before committing them to the database. I.e. this differs from how the Extermination Companies must use the API, as they are responsible for submitting in realtime the updated information they have. So it is important to understand both the methods for creating as well as updating data from internal systems to Rottedatabasen. Below we will go through the likely use of the  exposed methods in the Rottedatabasen API.

First step to integration with the API is ensuring authentication and authorization works. You can read more about how this is done [here](https://github.com/danmarksmiljoeportal/rotter/wiki/Authentication-and-Authorization).

# Integrating Security Schemes

The Security Scheme object is relatively simple as its main properties are mainly an address and a start and end date. It is the Extermination Company's responsibility to add and maintain their Security Schemes in the Rotte database, so we mainly expect that third party systems would retrieve these from the database in order to display them where needed.

To retrieve Security Schemes, you will use the method: GET / SecurityScheme.

# Integrating Rat Occurrences

The Rat Occurrence object is more complex and you will need to post to each one several times during its lifetime in order to keep its data up to date. 

To add a Rat Occurrence, you will use the method: POST / RatOccurrence.
As response, you will be given an {Id}, which you must add to the Rat Occurrence record in your own database.
When you later want update the Rat Occurrence, you will use this {Id} with the method PUT / RatOccurrence / {Id} in order to update the record to the Rotte database.

Municipalities might want to add information to Rat Occurrences that were posted by Extermination Companies, fx the adding of enforcement information or internal comments.

To retrieve Rat Occurrences created and updated by Extermination Companies, you can use the method POST / RatOccurrence / Search to extract records from the Rotte database. You can use the attribute UpdatedFrom to find records which were updated later than a time stamp on the object on your own database.

If you have Documents attached to your Rat Occurrences, you can use the methods POST / Document to add them and DELETE / Document / {Id} to remove them again. To update a document, you must first delete it, then add it again.

# Integrating Visits to regulated properties

The Visits to regulated property object is relatively simple as its main properties are mainly an address and an outcome of the visit. 

To add a Security Schemes, you will use the method: PUT / Visit (?). To update you will use PUT / Visit (?).

# Advanced Integration Options

Most extended features are accessible from the Rotte web site and need not be implemented into third party systems. But the methods are equally accessible, so you may choose to do so given it fits into your system strategy. 
* GET / Account - methods to obtain content of user's token.
* GET / Notification - methods for retrieving important messages from the system to either Municipality users or Extermination users.
* PUT / RatOccurrence / {Id} / Parent / Reject & Approve - in order to take over Rat Occurrences from R2-Exterminators who have sent them on to the Municipality for processing
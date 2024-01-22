The following guide presents an introduction to how we expect a system, managing the rat occurrence data for extermination companies, will integrate with the Rotte REST API. Throughout the page we will refer to methods in the API. Each of these methods will have been more thoroughly documented on swagger. You can find links to swagger pages on the [home page](https://github.com/danmarksmiljoeportal/rotter/wiki/). The following page will be presented in English. As the system in the past was developed using Danish terms, we have created a [glossary](https://github.com/danmarksmiljoeportal/rotter/wiki/Glossary) you can reference when in doubt.

# Main Data Objects

Systems mainly just need to worry about two main object types, namely Rat Occurrences and Security Schemes.

Rat Occurrences are registrations that cover the entire process of being informed about an observation of a rat, the property information, the follow-up activities, the extermination efforts, and the completion of the efforts. 

Security Schemes contain information about the contracts between Extermination Companies and households for the recurring rat extermination support.

Extermination Companies are responsible for submitting in realtime the updated information they have for both the object types. So it is important to understand both the methods for creating as well as updating data from internal systems to Rottedatabasen. Below we will go through the likely use of the  exposed methods in the Rottedatabasen API.

First step to integration with the API is ensuring authentication and authorization works. You can read more about how this is done [here](https://github.com/danmarksmiljoeportal/rotter/wiki/Authentication-and-Authorization).

# Integrating Security Schemes

The Security Scheme object is relatively simple as its main properties are an address and a start and end date.

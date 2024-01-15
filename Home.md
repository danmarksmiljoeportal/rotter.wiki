# Purpose and Reading Guide

Rotter collects and distributes information about rat occurrences and rat extermination in Denmark. The information is retrieved from Denmark's municipalities and extermination companies, who send in the data to the Rotte APIs. Besides the REST and SOAP endpoints, Rotter also offers two web sites where users can manage their data. These sites are especially useful for smaller extermination companies and municipalities who do not have their own systems for management of rat related activities.

The REST API has predictable resource-oriented URLs, accepts form-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes, authentication, and verbs.

You can learn more about using the REST service via Swagger. You can find links to these below.

| Environment | Type | Endpoint | 
| ----------- | ---------------- |----| 
| UDV | REST | https://?.udv.miljoeportal.dk/ |
| UDV | SOAP | https://?.udv.miljoeportal.dk/ |
| UDV | Swagger | https://?.udv.miljoeportal.dk/swagger/ |
| UDV | Bekæmper web site | https://jord-api.udv.miljoeportal.dk/openapi |
| UDV | Municipality web site | https://jord-report.udv.miljoeportal.dk/ |
| TEST | REST | https://?.udv.miljoeportal.dk/ |
| TEST | SOAP | https://?.udv.miljoeportal.dk/ |
| TEST | Swagger | https://?.udv.miljoeportal.dk/swagger/ |
| TEST | Bekæmper web site | https://jord-api.udv.miljoeportal.dk/openapi |
| TEST | Municipality web site | https://jord-report.udv.miljoeportal.dk/ |
| DEMO | REST | https://?.udv.miljoeportal.dk/ |
| DEMO | SOAP | https://?.udv.miljoeportal.dk/ |
| DEMO | Swagger | https://?.udv.miljoeportal.dk/swagger/ |
| DEMO | Bekæmper web site | https://jord-api.udv.miljoeportal.dk/openapi |
| DEMO | Municipality web site | https://jord-report.udv.miljoeportal.dk/ |
| PROD | REST | https://?.udv.miljoeportal.dk/ |
| PROD | SOAP | https://?.udv.miljoeportal.dk/ |
| PROD | Swagger | https://?.udv.miljoeportal.dk/swagger/ |
| PROD | Bekæmper web site | https://jord-api.udv.miljoeportal.dk/openapi |
| PROD | Municipality web site | https://jord-report.udv.miljoeportal.dk/ |


If you need information on how to use Swagger, we have added a small guideline [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Swagger---How-To).

If you need information on how to get authorized for using the REST endpoint, please click [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Authentication-and-Authorisation).

If you need information on how to use the public API to get parcels, please click [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Public-Parcel-API-Guideline).

If you need information on the necessary roles and rights in order to use methods in the REST service, please click [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Roles).

If you need help to get started using the REST API you can download the sample app from [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Sample-App).

For a general overview of what the different error messages mean you can click [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Errors).
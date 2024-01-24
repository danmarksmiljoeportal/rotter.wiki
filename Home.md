# Purpose and Reading Guide

Rotter collects and distributes information about rat occurrences and rat extermination in Denmark. The information is retrieved from Denmark's municipalities and extermination companies, who send in the data to the Rotte APIs. Besides the REST and SOAP endpoints, Rotter also offers two web sites where users can manage their data. These sites are especially useful for smaller extermination companies and municipalities who do not have their own systems for management of rat related activities.

The REST API has predictable resource-oriented URLs, accepts form-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes, authentication, and verbs.

You can learn more about using the REST service via Swagger. You can find links to these below.

| Environment | Type | Endpoint | 
| ----------- | ---------------- |----| 
| UDV | REST | https://rotte.udv.miljoeportal.dk/api/ |
| UDV | SOAP | https://services-rottereden.udv.miljoeportal.dk/Service.svc |
| UDV | Swagger | https://rotte.udv.miljoeportal.dk/api/swagger/ |
| UDV | Bekæmper web site | https://bekaemper.udv.miljoeportal.dk/ |
| UDV | Municipality web site (new) | https://rotte.udv.miljoeportal.dk/ |
| UDV | Municipality web site (old) | https://rottehullet.udv.miljoeportal.dk/ |
| TEST | REST | https://rotte.test.miljoeportal.dk/api/ |
| TEST | SOAP | https://services-rottereden.test.miljoeportal.dk/Service.svc |
| TEST | Swagger | https://rotte.test.miljoeportal.dk/swagger/api/ |
| TEST | Bekæmper web site | https://bekaemper.test.miljoeportal.dk/ |
| TEST | Municipality web site (new) | https://rotte.test.miljoeportal.dk/ |
| TEST | Municipality web site (old) | https://rottehullet.test.miljoeportal.dk/ |
| DEMO | REST | https://rotte.demo.miljoeportal.dk/api/ |
| DEMO | SOAP | https://services-rottereden.demo.miljoeportal.dk/Service.svc |
| DEMO | Swagger | https://rotte.demo.miljoeportal.dk/api/swagger/ |
| DEMO | Bekæmper web site | https://bekaemper.demo.miljoeportal.dk/ |
| DEMO | Municipality web site (new) | https://rotte.demo.miljoeportal.dk/ |
| DEMO | Municipality web site (old) | https://rottehullet.demo.miljoeportal.dk/ |
| PROD | REST | https://rotte.miljoeportal.dk/api/ |
| PROD | SOAP | https://services-rottereden.miljoeportal.dk/Service.svc |
| PROD | Swagger | https://rotte.miljoeportal.dk/api/swagger/ |
| PROD | Bekæmper web site | https://bekaemper.miljoeportal.dk/ |
| PROD | Municipality web site (new) | https://rotte.miljoeportal.dk/ |
| PROD | Municipality web site (old) | https://rottehullet.miljoeportal.dk/ |

If you need information on how to get authorized for using the REST endpoint, click [here](https://github.com/danmarksmiljoeportal/rotter/wiki/Authentication-and-Authorization).

If you need to know how to set up code to integrate to the REST endpoint, click [here] (https://github.com/danmarksmiljoeportal/rotter/wiki/Sample-App).
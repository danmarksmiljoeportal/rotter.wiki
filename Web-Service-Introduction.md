The following guideline describes how to use methods for the Rotte Web Service Newest Release. Notice that there are a lot of methods in the web service, which are only used for administrative purposes and will not be used by external service providers. If you cannot find answers to your questions in the guideline, you can contact support at miljoeportal@miljoeportal.dk. 

# Endpoints, Supporting Documents, Tools and Access
Rotte Web Services exist in three different releases.

The _test service_ will be the most unstable and should only be used by System Providers who want to get an early idea of what is being exposed and are willing to endure the issues that will always exist with new code versions. For being granted users with access to this environment you are asked to contact DMP.

The _demo service_ is made to ensure that System Providers have a stable environment to test their code. This environment is released earlier than the production version and will therefore ensure System Providers a way to check that their systems still work before newest code is released to production. The same users as being used for the test web service can also be used for demo.

The _production service_ is the environment that contains live production data. System Providers are generally not provided with users for this environment in order to avoid that test data is mistakenly sent to it.

The service endpoints can be found here:
> TEST: https://services-rottereden.test.miljoeportal.dk/Service.svc

> DEMO: https://services-rottereden.demo.miljoeportal.dk/Service.svc 

> PROD: https://services-rottereden.miljoeportal.dk/Service.svc

The Rottehullet Web Site and Bekæmper Sites use the same web service, so with access to these you may be able to study and derive the expected user experience for the offered methods:

> Test: https://rottehullet.test.miljoeportal.dk/ and https://bekaemper.test.miljoeportal.dk

> Demo: https://rottehullet.demo.miljoeportal.dk/ and https://bekaemper.demo.miljoeportal.dk

> Production: https://rottehullet.miljoeportal.dk/ and https://bekaemper.miljoeportal.dk

# Roles
From the Identity Provider, each user will be issued a Claims Based Token. Within this token is a Claim Type with Roles that define the type of access that a user will get in the Web Service. Restrictions apply to how methods can be used as well as what response objects will be returned, given the roles that a user has.

Any user wanting to use any method in the Web Service must have at least access to one role.

In the following, we will present a general idea on the roles that exist and what they are used for.

|Role|Description|
|--|--|
|miljoe_rottedata_indberetningsdata_skriv_stat|This role is granted to stakeholders with MST who needs extensive data insight.|
|miljoe_rottedata_indberetningsdata_administration_skriv_stat |This role is granted to IT-administrator with MST who needs top level access to manage all data. |
|miljoe_rottedata_administrationsdata_skriv_kom |This role is granted to municipality employees tasked with day to day handling of Rotteanmeldelser and Sikringsordninger.|
|miljoe_rottedata_administrationsdata_administration_skriv_kom|This role is granted to municipality employees tasked with the right to manage rat related data and information including the yearly reports (Indberetning).|
|miljoe_rottedata_indberetningsdata_laes_dmpsupport |This role is granted to DMP supporters. It gives them the right to view data but not change any data. |
|miljoe_rottedata_bekaempelsesfirmadata_skriv_bekaempelsesfirma|This role grants employees working at Bekæmpelsesfirma the right to manage their companies Rotteanmeldelser and Sikringsordning.|
|miljoe_rottedata_skriv_R2bekaemper|This role grants R2 Bekæmpere the right to create Rotteanmeldelser on their own Properties.|

# Service Operations Common Rules - All Methods
Service Operations all follow the same process in terms of authentication, authorisation and error handling.
![Service Operations](https://github.com/danmarksmiljoeportal/rotter/blob/main/assets/images/image1.png)

General Error Messages:
* Missing Roles: When the roles needed for the service operation are missing
* Missing CVR: SAML token does not contain the CVR 
* Unknown CVR: SAML token contains the CVR but does not exist in Myndighed or Bekaempelsesfirm
* Database Error 

Error Handling:
* In case of error the client has no other responsibilities. 

Security
* Access to the method, operations done using the method, as well as data returned from the method will be dependent on the roles that the user has (based on claims) as well as the organization he belongs to. The rules for access are set up in a configuration file for the service. 
* The calling application must - before using this method - have retrieved a SAML token  

Service Offering
* The service is offered by DMP to be used within environmental administration of Municipalities and the Ministry of Environment.

Service Quality
* One response is delivered to the client.

Call Method Category
* The method is Idempotent. The method can be called with the same parameters multiple times. Only the log system will be updated. 


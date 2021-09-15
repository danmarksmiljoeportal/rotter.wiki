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

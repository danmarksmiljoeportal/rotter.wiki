The following page describes the different methods offered for read, edit, update and delete of Paabud.

# Method: UpdateBekaempelsesfirmaPaabud
The UpdateBekaempelsesfirmaPaabud method will be used to both create and edit BekaempelsesfirmaPaabud objects.

**Business Rules**
* This method is called with BekaempelsesfirmaPaabud object.
* If the identifier of the BekaempelsesfirmaPaabud business object is set to GUID.EMPTY, then it means that the method will create a new BekaempelsesfirmaPaabud. If the value is different from GUID.EMPTY, then the method will look to update an existing object. Whenever the method is used, the response will include the Bekaempelsesfir-maPaabudID as well as ServiceResult. It is expected that applications using the web service will save the BekaempelsesfirmaPaabudID to-gether with the object so as to later be able to update the object – as well as to ensure that the object was properly updated via the service.


**Input Object**
|Properties|Type|Note|
|--|--|--|
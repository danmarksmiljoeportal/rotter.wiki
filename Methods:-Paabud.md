The following page describes the different methods offered for read, edit, update and delete of Paabud.

# Method: UpdateBekaempelsesfirmaPaabud
The UpdateBekaempelsesfirmaPaabud method will be used to both create and edit BekaempelsesfirmaPaabud objects.

**Business Rules**
* This method is called with BekaempelsesfirmaPaabud object.
* If the identifier of the BekaempelsesfirmaPaabud business object is set to GUID.EMPTY, then it means that the method will create a new BekaempelsesfirmaPaabud. If the value is different from GUID.EMPTY, then the method will look to update an existing object. Whenever the method is used, the response will include the BekaempelsesfirmaPaabudID as well as ServiceResult. It is expected that applications using the web service will save the BekaempelsesfirmaPaabudID to-gether with the object so as to later be able to update the object – as well as to ensure that the object was properly updated via the service.
* There is a special treatment for unknown {BekaempelsesfirmaPaabud}.{BekaempelsesfirmaCVR}. If the CVR is legal (8 digit number and does not exist in [Bekaempelsesfirma] table, then:

> a. Create new [Bekaempelsesfirma] record; Set:
> > i. [Bekaempelsesfirma].[Navn] = ”Ukendt {0}” where {0} is now() datetime<br>
> > ii. [CVR]= {BekaempelsesfirmaCVR}<br>
> > iii. [IsBekaempelsesfirma]=True<br>
> > iv. [IsGiftLeverandoer]=False<br>
> > v. [Active]=False<br>

> b. Send email to all useres where [Bruger].[AdminInfoModtager]=True<br>
> > i. Subject ”Ukendt CVR tilføjet Rottedatabasen”<br>
> > ii. Text ”Følgende ukendte CVR er tilføjet til Rottedatabasen: {0}” where {0} is the CVR of the new [Bekaempelsesfirma] record<br>

**Input Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique. If it is GUID.EMPTY, a new record is to be created.|
|Beskrivelse|String|Description of the Paabud given.|
|Dato|Datetime|Date of the BekaempelsesfirmaPaabud.|
|PaabudstypeId|Metadata Object Reference|When a paabud was given by the municipality to the Bekæmpelsesfirma or R2-bekæmper. Must not be set by Bekæmpelsesfirma or R2-bekæmper. Retrieve the possible values using the method: ReadPaabudstyper|
|MyndighedId|Object Reference|The Myndighed that gave the BekaempelsesfirmaPaabud. Retrieve the possible values using the method: ReadMyndigheder|
|BekaempelsesfirmaId|Guid|The Bekaempelsesfirma the Paabud was given to. Retrieve the possible values using the method: SearchBekaempelsesfirma|
|BekaempelsesfirmaCvr|Guid|Alternative way is specifying the Bekaempelsesfirma the Paabud was given to. Unique and not null or empty; 8 digit string.|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: SearchBekaempelsesfirmaPaabud
Search for Påbud, Henstillinger etc. given to Bekæmpelsesfirma or R2-bekæmpere.

**Business Rules**
* N/A

**Input Object**
|Properties|Type|Note|
|--|--|--|
|Ids|Guid|If this has any value, the method just returns BekaempelsesfirmaPaabud objects matching these IDs. Other criteria will be ignored when this criteria is used.|
|MaxRecords|Int|The max number of records to be returned from the search. System may have a default if none is set by the System Provider to avoid unnecessary load on the database.|
|OprettetAfBrugerId|Guid|Choice of the user that created the BekaempelsesfirmaPaabud.|
|DatoFra|Datetime|Returned BekaempelsesfirmaPaabud objects will have a Dato that is later than this value.|
|DatoTil|Datetime|Returned BekaempelsesfirmaPaabud objects will have a Dato that is earlier than this value.|
|PaabudstypeId|Metadata Object Reference|When a paabud was given by the municipality to the Bekæmpelsesfirma or R2-bekæmper. Must not be set by Bekæmpelsesfirma or R2-bekæmper. Retrieve the possible values using the method: ReadPaabudstyper|
|MyndighedId|Object Reference|Retrieve the possible values using the method: ReadMyndigheder|
|BekaempelsesfirmaId|Metadata Object Reference|Retrieve the possible values using the method: SearchBekaempelsesfirma|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier|
|Beskrivelse|String|Free text field|
|OprettetAfBruger|AuditInformation|Information on the user that created this object.|
|AendretAfBruger|AuditInformation|Information on the user that last changed this object.|
|Dato|Datetime|Date of the BekaempelsesfirmaPaabud.|
|PaabudstypeId|Metadata Object Reference|When a paabud was given by the municipality to the Bekæmpelsesfirma or R2-bekæmper. Must not be set by Bekæmpelsesfirma or R2-bekæmper. Retrieve the possible values using the method: ReadPaabudstyper|
|BekaempelsesfirmaId|Metadata Object Reference|Retrieve the possible values using the method: SearchBekaempelsesfirma|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- Unknown BekaempelsesfirmaPaabud ID: If {BekaempelsesfirmaPaabudID} is not 0 and does not exist in [BekaempelsesfirmaPaabud]. [ID_BekaempelsesfirmaPaabud]<br>- Illegal Myndighed Update (UPDATE CASE): IF user does NOT have the Web Service Right ”UpdateBekaempelsesfirmaPaabudAllMunicipalityRights” AND db value for existing [BekaempelsesfirmaPaabud].[ID_Myndighed] of the BekaempelsesfirmaPaabud db record (not value of InputObject) being updated is NOT the same as in the users token, THEN user does not have the right to update the BekaempelsesfirmaPaabud<br>- Illegal Myndighed Update (GENERAL CASE): IF user does NOT have the Web Service Right ”UpdateTilsynAllMunicipalityRights” AND attribute value for {Ejendom}.{MyndighedID} of the Tilsyn Input Object (not value of existing database record) is NOT the same as in the users token, THEN user does not have the right to up-date the Tilsyn.<br>- Year Already Closed Update (GENERAL CASE): If attribute value {BekaempelsesfirmaPaabud}.{Dato} for the Myndighed of the BekaempelsesfirmaPaabud being created/updated (see Myn-dighed via attribute {BekaempelsesfirmaPaabud}.{MyndighedID}) is in the same year and myndighed as an Indberetning (see year from column [Indberetning].[Aar] and Myndighed from [Indberetning].[ID_Myndighed]), THEN give an error if the [Status] of the indberetning is equal to 1 (Indberettet) OR 2 (Godkendt)<br>- Year Already Closed Update (UPDATE CASE): If db value [BekaempelsesfirmaPaabud].[Dato] for the Myndighed of the BekaempelsesfirmaPaabud being updated (see Myndighed via [BekaempelsesfirmaPaabud].[ID_Myndighed]) is in the same year and myndighed as an Indberetning (see year from column [Indberetning].[Aar] and Myndighed from [Indberetning].[ID_Myndighed]), THEN give an error if the [Status] of the indberetning is equal to 1 (Indberettet) OR 2 (Godkendt)<br>- Use Of Inactive Field (GENERAL CASE): If any option from any of the metadata records are saved to the new BekaempelsesfirmaPaabud object, where the metadata object is Inactive.<br>- Use Of Inactive Field (UPDATE CASE): If any option from any of the metadata records are saved to the new BekaempelsesfirmaPaabud object, where the metadata object is Inactive AND the metadata object was not already chosen before update for the specific BekaempelsesfirmaPaabud.<br>- Lack Required Fields: If any of the fields as specified in the description table for InputObject BekaempelsesfirmaPaabud is missing, then give an error message as well as list the lacking field(s)<br>- Illegal Identifiers: Checks that all specified Foreign Keys are legal.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: DeleteBekaempelsesfirmaPaabud
A simple method that deletes a [BekaempelsesfirmaPaabud].

**Business Rules**
* This method is called with an BekaempelsesfirmaPaabud Id

**Input Object**
|Properties|Type|Note|
|--|--|--|
|ID|Guid|Unique identifier of the record to be deleted|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- Unknown BekaempelsesfirmaPaabud ID: If {BekaempelsesfirmaPaabudID} does not exist in [BekaempelsesfirmaPaabud]. [ID_BekaempelsesfirmaPaabud]<br>- Illegal Myndighed Delete: IF user does NOT have the Web Service Right ”DeleteBekaempelsesfirmaPaabudAllMunicipalityRights” AND [BekaempelsesfirmaPaabud].[ID_Myndighed] of the BekaempelsesfirmaPaabud being deleted is NOT the same as in the users token, THEN user does not have the right to delete the BekaempelsesfirmaPaabud<br>- Year Already Closed Delete: If db value [BekaempelsesfirmaPaabud]. [Dato] for the Myndighed of the BekaempelsesfirmaPaabud being deleted (see Myndighed via [BekaempelsesfirmaPaabud].[ID_Myndighed]) is in the same year and myndighed as an Indberetning (see year from column [Indberetning].[Aar] and Myndighed from [Indberetning].[ID_Myndighed]), THEN give an error if the [Status] of the indberetning is equal to 1 (Indberettet) OR 2 (Godkendt)|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|
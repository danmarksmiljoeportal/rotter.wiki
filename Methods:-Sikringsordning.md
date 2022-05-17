The following page describes the different methods offered for read, edit, update and delete of Sikringsordning

# Method: UpdateSikringsordning
The UpdateSikringsordning method will be used to both create and edit Sikringsordning objects. This method is used for Municipality only. For the equivalent method for Bekæmpelsesfirma, please see method: UpdateMySikringsordning.

**Business Rules**
* This method is called with SikringsordningUpdate object.
* If the identifier of the Sikringsordning business object is set to ”0”, then it means that the method will create a new Sikringsordning. If the value is different from ”0”, then the method will look to update an existing object. Whenever the method is used, the response will include the SikringsordningID as well as ServiceResult. It is expected that applications using the web service will save the SikringsordningID to-gether with the object so as to later be able to update the object – as well as to ensure that the object was properly updated via the service.
* There is a special treatment for unknown {Sikringsordning}.{BekaempelsesfirmaCVR}. If the CVR is legal (8 digit number and does not exist in [Bekaempelsesfirma] table, then:

> a. Create new [Bekaempelsesfirma] record; Set:
> > i. [Bekaempelsesfirma].[Navn] = ”Ukendt {0}” where {0} is now() datetime<br>
> > ii. [CVR]= {BekaempelsesfirmaCVR}<br>
> > iii. [IsBekaempelsesfirma]=True<br>
> > iv. [IsGiftLeverandoer]=False<br>
> > v. [Active]=False<br>

> b. Send email to all users where [Bruger].[AdminInfoModtager]=True<br>
> > i. Subject ”Ukendt CVR tilføjet Rottedatabasen”<br>
> > ii. Text ”Følgende ukendte CVR er tilføjet til Rottedatabasen: {0}” where {0} is the CVR of the new [Bekaempelsesfirma] record<br>

**Input Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier|
|BekaempelsesfirmaId|Guid|Retrieve the possible values using the method: SearchBekaempelsesfirma|
|BekaempelsesfirmaCVR|Guid|Unique and not null or empty; 8 digit string.|
|Startdato|Datetime|When this Sikringsordning started; if known|
|Opsigelsesdato<br>- _Renamed to Ophoersdato from v22.2_|Datetime|When this Sikringsordning ended; if it happened|
|Ejendom {EjendomUpdate Object}|Ejendomsnummer: Int|A property number that can be found via DAWA. Is combined with MunicipalityCode to form a distinct identity.|
|Ejendom {EjendomUpdate Object}|Vejnavn: String|The name of the street of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom {EjendomUpdate Object}|Vejkode: Int|A street code that can be found via DAWA. Is combined with Husnr and Postnr to form a distinct identity.|
|Ejendom {EjendomUpdate Object}|Husnr: String|The house number of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom {EjendomUpdate Object}|Postnr: Int|The zip code of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom {EjendomUpdate Object}|Ejendomstype2: Enum|Enum for type of “Ejendom” - is a required value but since it is a recently added Property, many older Ejendom objects will be missing this value. Possible values are:<br>- ”Tilsynspligtig ejendom”<br>- ”Beboelsesejendom”<br>- ”Fødevarevirksomhed”<br>- ”Anden industri”<br>- ”Kommunal institution m.v.”<br>- ”Privat-, statslig- eller regional institution m.v.”<br>- ”Andet”|
|Ejendom {EjendomUpdate Object}|Side: string|Typically used to state more detailed address information like apartment number. In Denmark, often in the format “2. tv.”|
|Ejendom {EjendomUpdate Object}|Bemaerkninger: string|Free text field for comments|
|Ejendom {EjendomUpdate Object}|MyndighedId: GUID Reference|Retrieve the possible values using the method: ReadMyndigheder|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: SearchSikringsordning
Search for Sikringsordning for municipality.  This method is used for Municipality only. For the equivalent method for Bekæmpelsesfirma, please see method: ReadMySikringsordning

**Business Rules**
* N/A

**Input Object**
|Properties|Type|Note|
|--|--|--|
|Ids|Guid|Return a specific set of Objects based on their Ids|
|MaxRecords|Int|The max number of records to be returned from the search. System may have a default if none is set by the System Provider to avoid unnecessary load on the database.|
|BekaempelsesfirmaId|GUID reference|Retrieve the possible values using the method: SearchBekaempelsesfirma|
|Vejnavn|String|The name of the street of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it|
|Postnr|Int|The zip code of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Husnr|String|The house number of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendomstype2|Enum|Enum for type of “Ejendom” - is a required value but since it is a recently added Property, many older Ejendom objects will be missing this value. Possible values are:<br>- ”Tilsynspligtig ejendom”<br>- ”Beboelsesejendom”<br>- ”Fødevarevirksomhed”<br>- ”Anden industri”<br>- ”Kommunal institution m.v.”<br>- ”Privat-, statslig- eller regional institution m.v.”<br>- ”Andet”|
|IsActive|Bool|Whether the Sikringsordning has a date for Opsigelsesdato|
|OverwriteServiceMaxRecord|Bool|Makes it possible to return more than the max of 2000 set buy the system|
|Afloebsforholds|Array|Code List can be found here: https://teknik.bbr.dk/kodelister/0/1/0/Afloebsforhold|
|FromStartDate|Date|Search for sikringsordning startet after this date.|
|ToStartDate|Date|Search for sikringsordninger startet before this date.|
|FromOpsigelsesDate<br>- _Renamed to FromOphoersdato from v22.2_|Date|Search for sikringsordninger terminated after this date.|
|ToOpsigelsesDate<br>- _Renamed to ToOphoersdato from v22.2_|Date|Search for sikringsordninger terminated before this date.|
|UpdatedAfterDateTime|Datetime|Search for sikringsordninger created or updated after this date.|
|UpdatedUntilDateTime|Datetime|Search for sikringsordninger created or updated before this date.|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier|
|BekaempelsesfirmaId|Guid|Retrieve the possible values using the method: SearchBekaempelsesfirma|
|BekaempelsesfirmaCVR|Guid|Unique and not null or empty; 8 digit string.|
|Startdato|Datetime|When this Sikringsordning started; if known|
|Opsigelsesdato<br>- _Renamed to Ophoersdato from v22.2_|Datetime|When this Sikringsordning is no longer applicable|
|Ejendom {EjendomUpdate Object}|Ejendomsnummer: String|A property number that can be found via DAWA. Is combined with MunicipalityCode to form a distinct identity.|
|Ejendom {EjendomUpdate Object}|Vejnavn: String|The name of the street of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom {EjendomUpdate Object}|Vejkode: String|A street code that can be found via DAWA. Is combined with Husnr and Postnr to form a distinct identity.|
|Ejendom {EjendomUpdate Object}|Husnr: String|The house number of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom {EjendomUpdate Object}|Postnr: Int|The zip code of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom {EjendomUpdate Object}|Ejendomstype2: Enum|Enum for type of “Ejendom” - is a required value but since it is a recently added Property, many older Ejendom objects will be missing this value. Possible values are:<br>- ”Tilsynspligtig ejendom”<br>- ”Beboelsesejendom”<br>- ”Fødevarevirksomhed”<br>- ”Anden industri”<br>- ”Kommunal institution m.v.”<br>- ”Privat-, statslig- eller regional institution m.v.”<br>- ”Andet”|
|Ejendom {EjendomUpdate Object}|Side: string|Typically used to state more detailed address information like apartment number. In Denmark, often in the format “2. tv.”|
|Ejendom {EjendomUpdate Object}|Bemaerkninger: string|Free text field for comments|
|Ejendom {EjendomUpdate Object}|MyndighedId: GUID Reference|Retrieve the possible values using the method: ReadMyndigheder|
|Ejendom {EjendomUpdate Object}|Position: Point|Geospatial position of the Ejendom identified by x and y coordinates. |
|Ejendom {EjendomUpdate Object}|Koordinatsystem: int|The Coordinate System identifies the system used to interpret the coordinates. Possible values are:<br>- 32632 - UTM 32N (ETRS89)<br>- 25832 - Standard (25832)<br>- 3857 - Web Marcator<br>- 4322 - Lat/lon (DD)|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- Search Criteria Is Null|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: DeleteSikringsordning
A simple method that deletes a [Sikringsordning].  For the equivalent method for Bekæmpelsesfirma, please see method: DeleteMySikringsordning

**Business Rules**
* N/A

**Input Object**
|Properties|Type|Note|
|--|--|--|
|SikringsordningId|Guid|Unique identifier of the record to be deleted|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- Unknown Sikringsordning ID: If {SikringsordningID} does not exist in [Sikringsordning]. [ID_Sikringsordning]<br>- Illegal Myndighed Delete: IF user does NOT have the Web Service Right ”DeleteSikringsordningAllMunicipalityRights” AND [Ejendom].[ID_Myndighed] of the Sikringsordning being deleted is NOT the same as in the users token, THEN user does not have the right to delete the Sikringsordning<br>- In Use By Rotteanmeldelse: IF {Sikringsordning}.{SikringsordningID} exists in any [Rotteanmeldelse].[ID_Sikringsordning] then give error|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: UpdateMySikringsordning
The UpdateMySikringsordning method will be used to both create and edit Sikringsordning objects. This method is used for Bekaempelsesfirma only. For the equivalent method for Municipality, please see method: UpdateSikringsordning.

**Business Rules**
* This method is called with SikringsordningUpdate object.
* If the identifier of the Sikringsordning business object is set to GUID.EMPTY, then it means that the method will create a new Sikringsordning. If the value is different from GUID.EMPTY, then the method will look to update an existing object. Whenever the method is used, the response will include the SikringsordningID as well as ServiceResult. It is expected that applications using the web service will save the SikringsordningID together with the object so as to later be able to update the object – as well as to ensure that the object was properly updated via the service.
* There is a special treatment for unknown {Sikringsordning}.{BekaempelsesfirmaCVR}. If the CVR is legal (8 digit number and does not exist in [Bekaempelsesfirma] table, then:

> a. Create new [Bekaempelsesfirma] record; Set:
> > i. [Bekaempelsesfirma].[Navn] = ”Ukendt {0}” where {0} is now() datetime<br>
> > ii. [CVR]= {BekaempelsesfirmaCVR}<br>
> > iii. [IsBekaempelsesfirma]=True<br>
> > iv. [IsGiftLeverandoer]=False<br>
> > v. [Active]=False<br>

> b. Send email to all users where [Bruger].[AdminInfoModtager]=True<br>
> > i. Subject ”Ukendt CVR tilføjet Rottedatabasen”<br>
> > ii. Text ”Følgende ukendte CVR er tilføjet til Rottedatabasen: {0}” where {0} is the CVR of the new [Bekaempelsesfirma] record<br>

**Input Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier|
|BekaempelsesfirmaId|Guid|Retrieve the possible values using the method: SearchBekaempelsesfirma|
|BekaempelsesfirmaCVR|Guid|Unique and not null or empty; 8 digit string.|
|Startdato|Datetime|When this Sikringsordning started; if known|
|Opsigelsesdato<br>- _Renamed to Ophoersdato from v22.2_|Datetime|When this Sikringsordning ended; if it happened|
|Ejendom {EjendomUpdate Object}|Ejendomsnummer: Int|A property number that can be found via DAWA. Is combined with MunicipalityCode to form a distinct identity.|
|Ejendom {EjendomUpdate Object}|Vejnavn: String|The name of the street of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom {EjendomUpdate Object}|Vejkode: Int|A street code that can be found via DAWA. Is combined with Husnr and Postnr to form a distinct identity.|
|Ejendom {EjendomUpdate Object}|Husnr: String|The house number of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom {EjendomUpdate Object}|Postnr: Int|The zip code of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom {EjendomUpdate Object}|Ejendomstype2: Enum|Enum for type of “Ejendom” - is a required value but since it is a recently added Property, many older Ejendom objects will be missing this value. Possible values are:<br>- ”Tilsynspligtig ejendom”<br>- ”Beboelsesejendom”<br>- ”Fødevarevirksomhed”<br>- ”Anden industri”<br>- ”Kommunal institution m.v.”<br>- ”Privat-, statslig- eller regional institution m.v.”<br>- ”Andet”|
|Ejendom {EjendomUpdate Object}|Side: string|Typically used to state more detailed address information like apartment number. In Denmark, often in the format “2. tv.”|
|Ejendom {EjendomUpdate Object}|Bemaerkninger: string|Free text field for comments|
|Ejendom {EjendomUpdate Object}|MyndighedId: GUID Reference|Retrieve the possible values using the method: ReadMyndigheder|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- Unknown Sikringsordning ID: If {SikringsordningID} is not 0 and does not exist in [Sikringsordning]. [ID_Sikringsordning]<br>- Illegal Myndighed Update (UPDATE CASE): Check that the [User].[ID_bekaempelsesfirma] of the user who created the Sikringsordning ([Sikringsordning].[ID_User_CreatedBy]) is not null AND the same as that of the CVR claim in current user’s token AND the same as {Sikringsordning}.{ BekaempelsesfirmaID} (via [Bekaempelsesfirma].[CVR]).<br>- Illegal Myndighed Update (GENERAL CASE): Check that the CVR of the current user is from the same Bekaempelsesfirma as [Sikringsordning}.{BekaempelsesfirmaCVR}  AND not null.<br>- Lack Required Fields: If any of the fields as specified in the description table for InputObject Sikringsordning is missing, then give an error message as well as list the lacking field(s)
Illegal Identifiers: Checks that all specified Foreign Keys are legal.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: ReadMySikringsordning
This method does not take any input and returns as output only those Sikringsordning objects, that the user himself created

**Business Rules**
* The method is called with an interger of max records returned. If it is equal to 0, the default limit (below) will be used.
* If user is from Bekaempelsesfirma, then only return Sikringsordning objects where Sikringsordning.ID_Bekaempelsesfirma = the logged in user
* If user is from Myndighed, then only return Sikringsordning objects where [Sikringsordning]->[Ejendom].[ID_Myndighed] = the logged in user
* The result is limited up to 2000 records.

**Input Object**
|Properties|Type|Note|
|--|--|--|
|Ids|Guid|Return a specific set of Objects based on their Ids|
|MaxRecords|Int|The max number of records to be returned from the search. System may have a default if none is set by the System Provider to avoid unnecessary load on the database.|
|BekaempelsesfirmaId|Guid|Retrieve the possible values using the method: SearchBekaempelsesfirma|
|Vejnavn|String|The name of the street of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Postnr|Int|The zip code of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Husnr|String|The house number of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendomstype2|Enum|Enum for type of “Ejendom” - is a required value but since it is a recently added Property, many older Ejendom objects will be missing this value. Possible values are:<br>- ”Tilsynspligtig ejendom”<br>- ”Beboelsesejendom”<br>- ”Fødevarevirksomhed”<br>- ”Anden industri”<br>- ”Kommunal institution m.v.”<br>- ”Privat-, statslig- eller regional institution m.v.”<br>- ”Andet”|
|IsActive|Bool|Whether the Sikringsordning has a date for Opsigelsesdato|
|OverwriteServiceMaxRecord|Bool|Makes it possible to return more than the max of 2000 set buy the system|
|Afloebsforholds|Array|Code List can be found here: https://teknik.bbr.dk/kodelister/0/1/0/Afloebsforhold|
|FromStartDate|Date|Search for sikringsordning startet after this date.|
|ToStartDate|Date|Search for sikringsordninger startet before this date.|
|FromOpsigelsesDate<br>- _Renamed to FromOphoersdato from v22.2_|Date|Search for sikringsordninger terminated after this date.|
|ToOpsigelsesDate<br>- _Renamed to ToOphoersdato from v22.2_|Date|Search for sikringsordninger terminated before this date.|
|UpdatedAfterDateTime|Datetime|Search for sikringsordninger created or updated after this date.|
|UpdatedUntilDateTime|Datetime|Search for sikringsordninger created or updated before this date.|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier|
|BekaempelsesfirmaId|Guid|Retrieve the possible values using the method: SearchBekaempelsesfirma|
|BekaempelsesfirmaCVR|Guid|Unique and not null or empty; 8 digit string.|
|Startdato|Datetime|When this Sikringsordning started; if known|
|Opsigelsesdato<br>- _Renamed to Ophoersdato from v22.2_|Datetime|When this Sikringsordning ended; if it happened|
|Ejendom {EjendomUpdate Object}|Ejendomsnummer: String|A property number that can be found via DAWA. Is combined with MunicipalityCode to form a distinct identity.|
|Ejendom {EjendomUpdate Object}|Vejnavn: String|The name of the street of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom {EjendomUpdate Object}|Vejkode: String|A street code that can be found via DAWA. Is combined with Husnr and Postnr to form a distinct identity.|
|Ejendom {EjendomUpdate Object}|Husnr: String|The house number of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom {EjendomUpdate Object}|Postnr: Int|The zip code of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom {EjendomUpdate Object}|Ejendomstype2: Enum|Enum for type of “Ejendom” - is a required value but since it is a recently added Property, many older Ejendom objects will be missing this value. Possible values are:<br>- ”Tilsynspligtig ejendom”<br>- ”Beboelsesejendom”<br>- ”Fødevarevirksomhed”<br>- ”Anden industri”<br>- ”Kommunal institution m.v.”<br>- ”Privat-, statslig- eller regional institution m.v.”<br>- ”Andet”|
|Ejendom {EjendomUpdate Object}|Side: string|Typically used to state more detailed address information like apartment number. In Denmark, often in the format “2. tv.”|
|Ejendom {EjendomUpdate Object}|Bemaerkninger: string|Free text field for comments|
|Ejendom {EjendomUpdate Object}|MyndighedId: GUID Reference|Retrieve the possible values using the method: ReadMyndigheder|
|Ejendom {EjendomUpdate Object}|Position: Point|Geospatial position of the Ejendom identified by x and y coordinates. |
|Ejendom {EjendomUpdate Object}|Koordinatsystem: int|The Coordinate System identifies the system used to interpret the coordinates. Possible values are:<br>- 32632 - UTM 32N (ETRS89)<br>- 25832 - Standard (25832)<br>- 3857 - Web Marcator<br>- 4322 - Lat/lon (DD)|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- Search Criteria Is Null|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: DeleteMySikringsordning
A simple method that deletes a [Sikringsordning].  For the equivalent method for Municipality, please see method: DeleteSikringsordning

**Business Rules**
* N/A

**Input Object**
|Properties|Type|Note|
|--|--|--|
|SikringsordningId|Guid|Unique identifier of the record to be deleted|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- Unknown Sikringsordning ID: If {SikringsordningID} does not exist in [Sikringsordning]. [ID_Sikringsordning]<br>- Illegal Myndighed Delete: Check that the [User].[ID_bekaempelsesfirma] of the user who created the Sikringsordning ([Sikringsordning].[ID_User_CreatedBy]) is not null AND the same as that of the CVR claim in current user’s token<br>- In Use By Rotteanmeldelse: IF {Sikringsordning}.{SikringsordningID} exists in any [Rotteanmeldelse].[ID_Sikringsordning] then give error|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|
The following page describes the different methods offered for read, edit, update and delete of Tilsyn

# Method: UpdateTilsyn
The UpdateTilsyn method will be used to both create and edit Tilsyn objects.

**Business Rules**
* This method is called with TilsynRootUpdate object.
* If the identifier of the Tilsyn business object is set to GUID.EMPTY, then it means that the method will create a new Tilsyn. If the value is different from GUID.EMPTY, then the method will look to update an existing object. Whenever the method is used, the response will include the TilsynID as well as ServiceResult. It is expected that applications using the web service will save the TilsynID together with the object so as to later be able to update the object – as well as to ensure that the object was properly updated via the service.

**Input Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique. If it is GUID.EMPTY, a new record is to be created.|
|Besoegsdato|Datetime|Date of the Tilsyn|
|TilsynsResultats|Object Reference|The TilsynResultat values that should have been chosen for a Tilsyn to be returned|
|IsHome|Bool|Whether the owner of the Ejendom was home during the Tilsyn.|
|Ejendom {EjendomUpdate Object}|Ejendomsnummer: String|A property number that can be found via DAWA. Is combined with MunicipalityCode to form a distinct identity.|
|Ejendom {EjendomUpdate Object}|Vejnavn: String|The name of the street of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom {EjendomUpdate Object}|Vejkode: String|A street code that can be found via DAWA. Is combined with Husnr and Postnr to form a distinct identity.|
|Ejendom {EjendomUpdate Object}|Husnr: String|The house number of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom {EjendomUpdate Object}|Postnr: Int|The zip code of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom {EjendomUpdate Object}|Ejendomstype2: Enum|Enum for type of “Ejendom” - is a required value but since it is a recently added Property, many older Ejendom objects will be missing this value. Possible values are:<br>- ”Tilsynspligtig ejendom”<br>- ”Beboelsesejendom”<br>- ”Fødevarevirksomhed”<br>- ”Anden industri”<br>- ”Kommunal institution m.v.”<br>- ”Privat-, statslig- eller regional institution m.v.”<br>- ”Andet”|
|Ejendom {EjendomUpdate Object}|Side: String|Typically used to state more detailed address information like apartment number. In Denmark, often in the format “2. tv.”|
|Ejendom {EjendomUpdate Object}|Bemaerkninger: string|Free text field for comments|
|Ejendom {EjendomUpdate Object}|MyndighedId: GUID Reference|Retrieve the possible values using the method: ReadMyndigheder|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Data|Guid|Unique identifier|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: SearchTilsyn
Search for Tilsyn.

**Business Rules**
* N/A

**Input Object**
|Properties|Type|Note|
|--|--|--|
|MaxRecords|Int|The max number of records to be returned from the search. System may have a default if none is set by the System Provider to avoid unnecessary load on the database.|
|Ids|Guid|If this has any value, the method just returns Tilsyn objects match-ing these IDs. Other criteria will be ignored when this criteria is used.|
|Vejnavn|String|The name of the street of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Husnr|String|The house number of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Postnr|Int|The zip code of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendomstype2|String|Enum for type of “Ejendom” - is a required value but since it is a recently added Property, many older Ejendom objects will be missing this value. Possible values are:<br>- ”Tilsynspligtig ejendom”<br>- ”Beboelsesejendom”<br>- ”Fødevarevirksomhed”<br>- ”Anden industri”<br>- ”Kommunal institution m.v.”<br>- ”Privat-, statslig- eller regional institution m.v.”<br>- ”Andet”|
|MyndighedId|Object Reference|Retrieve the possible values using the method: ReadMyndigheder|
|BesoegsdatoFra|Datetime|Returned Tilsyn objects will have a Besoegsdato that is later than this value|
|BesoegsdatoTil|Datetime|Returned Tilsyn objects will have a Besoegsdato that is earlier than this value.|
|TilsynsResultats|Array|The TilsynResultat values that should have been chosen for a Tilsyn to be returned|
|OprettetAfBrugerId|Guid|Choice of the user that created the Tilsyn|
|Afloebsforholds|Array|Code List can be found here: https://teknik.bbr.dk/kodelister/0/1/0/Afloebsforhold|
|IsHome|Bool|Whether the owner of the Ejendom was home during the Tilsyn.|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier|
|Besoegsdato|Datetime|Date of the Tilsyn|
|Bemaerkninger|String|Free text field for comments|
|Tilsynsresultat|Array|The TilsynResultat values that should have been chosen for a Tilsyn to be returned|
|IsHome|Bool|Whether the owner of the Ejendom was home during the Tilsyn.|
|OprettetAfBruger|AuditInformation|The user who created the Tilsyn object.|
|Ejendom|Ejendomsnummer: String|A property number that can be found via DAWA. Is combined with MunicipalityCode to form a distinct identity.|
|Ejendom|Vejnavn: String|The name of the street of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom|Vejkode: String|A street code that can be found via DAWA. Is combined with Husnr and Postnr to form a distinct identity.|
|Ejendom|Husnr: String|The house number of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom|Postnr: Int|The zip code of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom|Ejendomstype2: Enum|Enum for type of “Ejendom” - is a required value but since it is a recently added Property, many older Ejendom objects will be missing this value. Possible values are:<br>- ”Tilsynspligtig ejendom”<br>- ”Beboelsesejendom”<br>- ”Fødevarevirksomhed”<br>- ”Anden industri”<br>- ”Kommunal institution m.v.”<br>- ”Privat-, statslig- eller regional institution m.v.”<br>- ”Andet”|
|Ejendom|Side: String|Typically used to state more detailed address information like apartment number. In Denmark, often in the format “2. tv.”|
|Ejendom|Bemaerkninger: string|Free text field for comments|
|Ejendom|MyndighedId: GUID Reference|Retrieve the possible values using the method: ReadMyndigheder|
|Ejendom|Position: Point|Geospatial position of the Ejendom identified by x and y coordinates.||
|Ejendom|Koordinatsystem: int|The Coordinate System identifies the system used to interpret the coordinates.Possible values are:<br>- 32632 - UTM 32N<br>- (ETRS89)<br>- 25832 - Standard (25832)<br>- 3857 - Web Marcator<br>- 4322 - Lat/lon (DD)|
|Ejendom|Zone: Metadata Object Reference|Retrieve the possible values using the method: ReadZone|
|Ejendom|Ejendomstype: Metadata Object Reference|Retrieve the possible values using the method: ReadEjendomstyper|
|Ejendom|Afloebsforhold: Int|Code List can be found here: https://teknik.bbr.dk/kodelister/0/1/0/Afloebsforhold|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- Unknown Tilsyn ID: If {TilsynID} is not 0 and does not exist in [Tilsyn]. [ID_Tilsyn]<br>- Illegal Myndighed Update (UPDATE CASE): IF user does NOT have the Web Service Right ”UpdateTilsynAllMunicipalityRights” AND db value for existing [Ejendom].<br>- [ID_Myndighed] of the Tilsyn db record (not value of InputObject) being updated is NOT the same as in the users token, THEN user does not have the right to update the Tilsyn.<br>- Illegal Myndighed Update (GENERAL CASE): IF user does NOT have the Web Service Right ”UpdateTilsynAllMunicipalityRights” AND attribute value for {Ejendom}.{MyndighedID} of the Tilsyn In-putObject (not value of existing database record) is NOT the same as in the users token, THEN user does not have the right to up-date the Tilsyn.<br>- Year Already Closed Update (GENERAL CASE): If attribute value {Tilsyn}.{Besoegsdato} for the Myndighed of the Tilsyn being created/updated (see Myndighed via attribute {Ejendom}.{MyndighedID}) is in the same year and myndighed as an Indberetning (see year from column [Indberetning].[Aar] and Myn-dighed from [Indberetning].[ID_Myndighed]), THEN give an error if the [Status] of the indberetning is equal to 1 (Indberettet) OR 2 (Godkendt)<br>- Year Already Closed Update (UPDATE CASE): If db value [Tilsyn].[Besoegsdato] for the Myndighed of the Tilsyn being updat-ed (see Myndighed via [Ejendom].[ID_Myndighed]) is in the same year and myndighed as an Indberetning (see year from column [Indberetning].[Aar] and Myndighed from [Indbe-retning].[ID_Myndighed]), THEN give an error if the [Status] of the indberetning is equal to 1 (Indberettet) OR 2 (Godkendt)<br>- Use Of Inactive Field (GENERAL CASE): If any option from any of the metadata records are saved to the new Tilsyn object, where the metadata object is Inactive.<br>- Use Of Inactive Field (UPDATE CASE): If any option from any of the metadata records are saved to the new Tilsyn object, where the metadata object is Inactive AND the metadata object was not already chosen before update for the specific Tilsyn.<br>- Lack Required Fields: If any of the fields as specified in the de-scription table for InputObject Tilsyn is missing, then give an error message as well as list the lacking field(s)<br>- Illegal Identifiers: Checks that all specified Foreign Keys are legal.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: DeleteTilsyn
A simple method that deletes a [Tilsyn].

**Business Rules**
* This method is called with an Tilsyn Id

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
|ErrorMessage|String|- General error message<br>- Unknown Tilsyn ID: If {TilsynID} does not exist in [Tilsyn]. [ID_Tilsyn]<br>- Illegal Myndighed Delete: IF user does NOT have the Web Service Right ”DeleteTilsynAllMunicipalityRights” AND [Ejendom].[ID_Myndighed] of the Tilsyn being deleted is NOT the same as in the users token, THEN user does not have the right to delete the Tilsyn<br>- Year Already Closed Delete: If db value [Tilsyn].[Besoegssdato] for the Myndighed of the Tilsyn being deleted (see Myndighed via [Ejendom].[ID_Myndighed]) is in the same year and myndighed as an Indberetning (see year from column [Indberetning].[Aar] and Myndighed from [Indberetning].[ID_Myndighed]), THEN give an error if the [Status] of the indberetning is equal to 1 (Indberettet) OR 2 (Godkendt)<br>- In Use By Rotteanmeldelse: IF {Tilsyn}.{TilsynID} exists in any [Rotteanmeldelse].[ID_Tilsyn] then give error|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|
The following page describes the different methods offered for read, edit, update and delete of Rotteanmeldelse

# Method: UpdateRotteanmeldelse
The UpdateRotteanmeldelse method will be used to both create and edit Rotteanmeldelse objects.

**Business Rules**
* If the identifier of the Rotteanmeldelse business object is set to GUID.EMPTY, then it means that the method will create a new Rotteanmeldelse. If the value is different from GUID.EMPTY, then the method will look to update an existing object. Whenever the method is used, the response will include the RotteanmeldelseID as well as ServiceResult. It is expected that applications using the web service will save the RotteanmeldelseID together with the object so as to later be able to update the object – as well as to ensure that the object was properly updated via the service.
* Municipalities are required to send completed Rotteanmeldelse. This means that the Service Provider will receive an error if any data is missing. But, we allow Bekæmpelsesfirmaer and R2-bekæmpere to register Rotteanmeldelse without a “Afslutningsdato” as to make it possible to use the web service for storing ongoing work. We do although allow Municipalities to edit Rotteanmeldelse belonging to ekæmpelsesfirmaer and R2-bekæmpere within their Municipality even if these do not have an “Afslutningsdato” yet.
* You cannot create more than one Rotteanmeldelse on the same address at the same time, when it was performed by the same Bekæmpelsesfirma or R2 Bekæmper at the same position on the Ejendom. Same address is in the system interpreted as “adgangsadresse”, i.e. “Vejnavn”, “Husnr” and “Postnummer”. So generally, two apartments in the same building is interpreted as the same address. 
* You cannot create a Rotteanmeldelse within 28 days of another Rotteanmeldelse on the same address, when it was performed by the same Bekæmpelsesfirma or R2 Bekæmper at the same position on the Ejendom. Logic being, that you need to reopen and continue the earlier one instead of making a new one.
* Municipalities can add and update Rotteanmeldelse within their own borders.
* Bekæmpelsesfirma and R2-bekæmpere can only create/update Rotteanmeldelse that belong to them. 
* From Version 20.3 the users can specify not only the amount of poison that was used (brought out) to combat the rat occurrence, but also how much of this poison was brought back again after completion. From v21.1 this returned poison information will be required for each type of poison used.
* From Version 22.2, when logged in user is from a bekæmpelsesfirma OR is an R2-bekæmper then we will have the following extended rule:<br>1) If user is updating a Rotteanmeldelse and all the array of {Giftanvendelse} objects does not contain at least all of the exact same [RotteanmeldelseGiftAnvendelse] objects as already exist on the database for it, we will throw error: "Du må ikke ændre på allerede indleverede giftanvendelsesobjekter. Hvis du har lavet en fejl må du registrere nye objekter og sidenhen tage de fejlagtige objekter retur når du lukker anmeldelsen."<br>2) In other words, you cannot allow change of already posted {Giftanvendelse} objects; you can only “edit” these by adding additional {Giftanvendelse} objects OR undo them when completing the rotteanmeldelse by adding appropriate GiftReturned objects.

**Input Object**
|Properties|Type|Note|
|--|--|--|
|ID|GUID|Set to null when creating new Rotteanmeldelse<br>Set to existing Rotteanmeldelse GUID when updating Rotteanmeldelse
|IsIndendoers|Bool|Proposed UI title: “Observationssted”<br>Displayed as two options in the UI<br>“Indendørs” (True)<br>“Udendørs” (False)|
|RoegProeveForetaget|Bool|Whether a smoke test (“røgprøve”) was carried out for the Rotteanmeldelse. Not relevant for R2-bekæmpere.|
|IngenRoegproeveAarsag|Object Reference|Only used when RoegProeveForetaget = FALSE.<br>The reason that no smoke test was carried out. Options presented as a single select dropdown. Retrieve the possible values using the method: ReadIngenRoegProeveAarsager|
|BekaempelseForetaget|Bool|Whether extermination efforts were carried out. When values were not added for properties Giftanvendelses and Bekaempelsestypes, you will normally set this value to False. If these properties do have values, you will want to set this value to True.|
|IngenBekaempelseAarsag|Object Reference|Only used when RoegProeveForetaget = FALSE.<br>The reason that no extermination effort was carried out. Options presented as a single select dropdown. Retrieve the possible values using the method:  ReadIngenBekaempelseAarsager|
|BeboereInformeret|Bool|True if the residents of the Ejendom were informed of the extermination efforts.|
|Anmeldelsesdato|Datetime|The date the rat sighting was first observed. Required value for all Rotteanmeldelse.|
|Afslutningsdato|Datetime|The date the rat extermination effort was completed. This value can be null for Rotteanmeldelser from Bekæmpelsesfirmaer and R2-bekæmpere, since they are allowed to save draft or ongoing work. Municipalities must although always add this date since they are required to only commit Rotteanmeldelser that are completed.|
|Position|Point {<br>X: double<br>Y: double<br>}|When the actual location where the extermination of the rat took place is different from the position of the Ejendom (as per the coordinates retrieved from DAWA), then Service Provider should insert the exact location values here.<br>Geospatial position identified by x and y coordinates.|
|Koordinatsystem|Enum|Coordinate System identifies the system used to interpret the coordinates. Possible values are:<br>- 32632 - UTM 32N (ETRS89)<br>- 25832 - Standard (25832)<br>- 3857 - Web Marcator<br>- 4322 - Lat/lon (DD)|
|Bemaerkning|String|Free text field for comments fromMunicipalities. Cannot be updated by Bekaempelsesfirma and Bekaemper. |
|BFBemaerkning|String|Free text field to be used for comments by Bekaempelsesfirma and Bekaemper. Can be updated by Municipalities.|
|Dyr|GUID Array Reference|Set the type of animal sighting with this property. Retrieve the possible values using the method: ReadDyr|
|HaandhaevelseGennemfoert|Bool|Is in UI known as “Håndhævelse gennemført”<br>When set to TRUE, the user will be able to and must give a value for {Paabudstypes} and {Haandhaevelsestype}.|
|Haandhaevelsestype|Enum|Is now in UI known as “Håndhævelsestype”<br>When a reprimand was given by the municipality to the Bekæmpelsesfirma or R2-bekæmper. Must not be set or seen by Bekæmpelsesfirma or R2-bekæmper. Allowed values are:<br>- Henstilling<br>- Forvarsel om påbud<br>- Påbud<br>From Version 20.3, this field can only and must be given value when {HaandhaevelsesGennemfoert} is TRUE|
|Paabudstypes|GUID Array Reference|Is now in UI known as “Håndhævelseskategorier”<br>When a reprimand of sorts was given by the municipality to the Bekæmpelsesfirma or R2-bekæmper. Must not be set or seen  by Bekæmpelsesfirma or R2-bekæmper. Retrieve the possible values using the method: ReadPaabudstyper<br>From Version 20.3, this field can only and must be given value when {HaandhaevelsesGennemfoert} is TRUE|
|RotterObserverets|GUID Array Reference|The possible values to the question of what type of rat sighting there was. Retrieve the possible values using the method: ReadRotterObserveret|
|Aarsags|GUID Array Reference|The probable reason that the rat problem occured. Retrieve the possible values using the method: ReadAarsager|
|GiftAnvendelses {Gift Object}|Maengde: Double|Amount of poison used|
|GiftAnvendelses {Gift Object}|Gift: GUID Reference|Poison used. Retrieve the possible values using the method: ReadGift |
|GiftAnvendelses {Gift Object}|GiftType: GUID Reference|The categorization of the poison. Retrieve the possible values using the method: ReadGifttyper|
|GiftAnvendelses {Gift Object}|Datetime: Dato|Date of use|
|GiftReturned (Object)|Maengde: Double|Amount of poison returned|
|GiftReturned (Object)|Gift: GUID Reference|Poison returned. Retrieve the possible values using the method: ReadGift |
|GiftReturned (Object)|GiftType: GUID Reference|The categorization of the poison. Retrieve the possible values using the method: ReadGifttyper|
|Opfoelgningsdatoer|Date Array|Past or future dates where the Rotteanmeldelse was visited or is planned to be visited again.|
|Tilsyn|Object Array|Include Tilsyn input objects, if the Rotteanmeldelse was created in connection with a Tilsyn (kampagne).|
|Bekaempelsesudfoerende|Enum|This value decides who the Rotteanmeldelse belongs to. Possible values are:<br>- “Kommunal bekæmpelse - bekæmpelsesfirma”<br>- “Kommunal bekæmpelse - eget personale”<br>- “Privat bekæmpelse (R1-autorisation)”<br>- “Privat bekæmpelse (R2-autorisation)”|
|Bekaempelsesfirma|GUID Reference|The Bekæmpelsesfirma or R2-bekæmper responsible for the Rotteanmeldelse. Retrieve the possible values using the method: SearchBekaempelsesfirma|
|Bekaemper|String|A rotteanmeldelse must always be tagged with either a value for Bekaemper (name) and/or autorisationsnummer. To learn more about autorisationsnummer, please contact https://mab.mst.dk/. |
|Autorisationsnummer|String|_See above_|
|DocumentToDelete|Array of GUIDs|Array of DocumentID that user wishes to remove/delete from this Rotteanmeldelse. Can only be done by using this property in this method.|
|Ejendom {EjendomUpdate Object}|Ejendomsnummer: String|A property number that can be found via DAWA. Is combined with MunicipalityCode to form a distinct identity.|
|Ejendom {EjendomUpdate Object}|Vejnavn: String|The name of the street of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom {EjendomUpdate Object}|Vejkode: String|A street code that can be found via DAWA. Is combined with Husnr and Postnr to form a distinct identity.|
|Ejendom {EjendomUpdate Object}|Husnr: String|The house number of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom {EjendomUpdate Object}|Postnr: Int|The zip code of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom {EjendomUpdate Object}|Ejendomstype2: Enum|Enum for type of “Ejendom” - is a required value but since it is a recently added Property, many older Ejendom objects will be missing this value. Possible values are:<br>- ”Tilsynspligtig ejendom”<br>- ”Beboelsesejendom”<br>- "Fødevarevirksomhed”<br>- ”Anden industri”<br>- ”Kommunal institution m.v.”<br>- ”Privat-, statslig- eller regional institution m.v.”<br>- ”Andet”|
|Ejendom {EjendomUpdate Object}|Side: String|Typically used to state more detailed address information like apartment number. In Denmark, often in the format “2. tv.”|
|Ejendom {EjendomUpdate Object}|Bemaerkninger: string|Free text field for comments|
|Ejendom {EjendomUpdate Object}|MyndighedId: Object Reference|Retrieve the possible values using the method: ReadMyndigheder|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|RotteanmeldelseID|GUID Reference|Identifier of a new created Rotteanmeldelse, so that Service Provider can update reference in own system.|
|Success|String|Indicates if the request was a success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error messages.<br>- Cannot Update Deleted Rotteanmeldelse: User is trying to update a Rotteanmeldelse object where [Rotteanmeldelse].[IsDeleted]=1<br>- Illegal Myndighed Update (UPDATE CASE): IF user does NOT have the Web Service Right ”UpdateRotteanmeldelseAllMunicipalityRights” AND db value for existing [Ejendom].[ID_Myndighed] of the Rotteanmeldelse db record (not value of InputObject) being updated is NOT the same as in the users token, THEN user does not have the right to update the Rotteanmeldelse.<br>- Illegal Myndighed Update (GENERAL CASE): IF user does NOT have the Web Service Right ”UpdateRotteanmeldelseAllMunicipalityRights” AND attribute value for {Ejendom}.{MyndighedID} of the Rotteanmeldelse InputObject (not value of existing database record) is NOT the same as in the users token, THEN user does not have the right to update the Rotteanmeldelse.<br>- Year Already Closed Update: If attribute value {Rotteanmeldelse}.{Afslutningsdato} for the Myndighed of the Rotteanmeldelse being created/updated (see Myndighed via attribute {Ejendom}.{MyndighedID}) is in the same year and myn-dighed as an Indberetning (see year from column [Indberetning].[Aar] and Myndighed from [Indberetning].[ID_Myndighed]), THEN give an error if the [Status] of the indberetning is equal to 1 (Indberettet) OR 2 (Godkendt)<br>- Year Already Closed Update (UPDATE CASE): If db value [Rotteanmeldelse].[Afslutningsdato] for the Myndighed of the Rotteanmeldelse being updated (see Myndighed via [Ejendom].[ID_Myndighed]) is in the same year and myndighed as an Indberetning (see year from column [Indberetning].[Aar] and Myn-dighed from [Indberetning].[ID_Myndighed]), THEN give an error if the [Status] of the indberetning is equal to 1 (Indberettet) OR 2 (Godkendt)<br>- Use Of Inactive Field (GENERAL CASE): If any option from any of the metadata records are saved to the new Rotteanmeldelse object, where the metadata object is Inactive.<br>- Use Of Inactive Field (UPDATE CASE): If any option from any of the metadata records are saved to the new Rotteanmeldelse object, where the metadata object is Inactive AND the metadata object was not already chosen before update for the specific Rotteanmeldelse.<br>- Lack Required Fields: If any of the fields as specified in the description table for InputObject Rotteanmeldelse is missing, then give an error message as well as list the lacking field(s).<br>- Illegal Identifiers: Checks that all specified Foreign Keys are legal. Most properties are not required when chosen Dyr value is not “Rotte”.<br>- GiftReturned: From V20.3, the new GiftReturned object is offered with several validation rules:<br>-- There must never be GiftReturned objects with Gift/GiftType pair that does not exist in GiftAnvendelse<br>-- There must never be duplicate Gift/GiftType pairs in GiftReturned objects as each object should just return the total for each distinct pair.<br>-- There must never for any Gift/GiftType pair be returned a larger amount of poison that the total used for the same pair inGiftAnvendelse objects.<br>-- GiftReturned: From V21.1, the new GiftReturned object is always required if there is a similar (by distinct Gift/GiftType pair) GiftAnvendelses object as user must for each pair inform system how much poison was returned, even if the amount is 0.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: SearchRotteanmeldelse
The method for SearchRotteanmeldelse is both used for search as well as read, since the method returns full Rotteanmeldelse objects. If need-ing to just return all information for one Rotteanmeldelse, you would this use the SearchRotteanmeldelse with just the ID of the Rotteanmeldelse as filter (ensuring you just get this one object re-turned)

**Business Rules**
* This method is called with a RotteanmeldelseSearch. The search structure will use just those attributes where value is not null. Between all attributes there is ”AND” clauses; exception is within the attributes that take arrays of IDs (e.g. PaabudID, RotterObserveretID, etc.) – within each ID in these arrays is ”OR” clauses.
* The result is limited up to 2000 records.

**Input Object**
|Properties|Type|Note|
|--|--|--|
|Ids|GUID Array|If this has any value, the method just returns Rotteanmeldelse objects matching these IDs. Other criteria will be ignored when this criteria is used.|
|MaxRecords|Int|The max number of records to be returned from the search. System may have a default if none is set by the System Provider to avoid unnecessary load on the database.|
|IsDeleted|Bool|Set to Null to ignore filter<br>Set to True to only return deleted Objects<br>Set to False to only return non deleted Objects|
|MyndighedId|GUID Reference|Retrieve the possible values using the method: ReadMyndigheder|
|BekaempelsesfirmaId|GUID Reference|The Bekæmpelsesfirma or R2-bekæmper responsible for the Rotteanmeldelse. Retrieve the possible values using the method: SearchBekaempelsesfirma|
|IngenBekaempelseAarsagId|GUID Reference|The reason why no extermination effort was carried out.<br>Retrieve the possible values using the method: ReadIngenBekaempelseAarsagerIf it has value(s) then all Rotteanmeldelse records with these IngenBekaempelseAarsagIDs registered will be returned as result of query.|
|IngenRoegProeveAarsagId|GUID Reference|If it has value(s) then all Rotteanmeldelse records with these IngenRoegProeveAarsagIDs registered will be returned as result of query. Only used when RoegProeveForetaget = FALSE.<br>The reason that no smoke test was carried out. Options presented as a single select dropdown. Retrieve the possible values using the method: ReadIngenRoegProeveAarsager|
|Ejendomstype2|Enum|Enum for type of “Ejendom” - is a required value but since it is a recently added Property, many older Ejendom objects will be missing this value. Possible values are:<br>- ”Tilsynspligtig ejendom”<br>- ”Beboelsesejendom”<br>- ”Fødevarevirksomhed”<br>- ”Anden industri”<br>- ”Kommunal institution m.v.”<br>- ”Privat-, statslig- eller regional institution m.v.”<br>- ”Andet”|
|AnmeldelsesdatoFra|Datetime|The date the rat sighting was first observed. Required value for all Rotteanmeldelse.<br>Nullable. It will be ignored if null. >= [Rotteanmeldelse].[Anmeldelsesdato]|
|AnmeldelsesdatoTil|Datetime|The date the rat sighting was first observed. Required value for all Rotteanmeldelse.<br>Nullable. It will be ignored if null. <= [Rotteanmeldelse].[Anmeldelsesdato]|
|AntalOpfoelgningsdatoerSearchType|Enum|These three attributes are together used to make queries based on the number of [Opfoelgningsdato] related records of a Rotteanmeldelse. AntalOpfoelgningsdatoerSearchType offers 4 options: <br><u>1: ”Mellem” (Between – using both Value1 and Value2)</u><br>Value1<=Count (number of [Opfoelgningsdato] records related to the Rotteanmeldelse) Value2>=Count (number of [Opfoelgningsdato] records related to the Rotteanmeldelse)<br><u>2: ”Færre end” (Less than – using just Value2)</u><br> Value2>Count (number of [Opfoelgningsdato] records related to the Rotteanmeldelse) <br><u>3: ”Flere end” (More than – using just Value1)</u><br> Value1<Count (number of [Opfoelgningsdato] records related to the Rotteanmeldelse) <br><u>4: ”Præcist” (Exactly – using just Value1)</u><br> Value1=Count (number of [Opfoelgningsdato] records related to the Rotteanmeldelse)|
|AntalOpfoelgningsdatoerValueStart (Value 1)|int|_As above_|
|AntalOpfoelgningsdatoerValueEnd (Value 2)|int|_As above_|
|UdfoertMedSikringsordning|Bool|Nullable. It will be ignored if null.|
|RoegproeveForetaget|Bool|Nullable. It will be ignored if null. Whether a smoke test (“røgprøve”) was carried out for the Rotteanmeldelse. Not relevant for R2-bekæmpere.|
|AfslutningsdatoFra|Datetime|Nullable. It will be ignored if null. >= [Rotteanmeldelse].[Afslutningsdato]|
|AfslutningsdatoTil|Datetime|Nullable. It will be ignored if null. <= [Rotteanmeldelse].[Afslutningsdato]|
|TidsrumMellemAnmeldAfslutSearchType|Enum|These three attributes are together used to make queries based on the number of days between ‘Anmeldelsesdato’ and ‘Afslutningsdato” of a Rotteanmeldelse. TidsrumMellemAnmeldAfslutSearchType offers 4 options:<br><u>1: ”Mellem” (Between – using both Value1 and Value2)</u><br>Value1<= Round([Afslutningsdato] minus [Anmeldelsesdato] in days) Value2>= Round([Afslutningsdato] minus [Anmeldelsesdato] in days)<br><u>2: ”Færre end” (Less than – using just Value2)</u><br>Value2> Round([Afslutningsdato] minus [Anmeldelsesdato] in days)<br><u>3: ”Flere end” (More than – using just Value1)</u><br>Value1> Round([Afslutningsdato] minus [Anmeldelsesdato] in days)<br><u>4: ”Præcist” (Exactly – using just Value1)</u><br>Value1= Round([Afslutningsdato] minus [Anmeldelsesdato] in days)|
|TidsrumMellemAnmeldAfslutValueStart|int|_As above_|
|TidsrumMellemAnmeldAfslutValueEnd|int|_As above_|
|BeboereInformeret|Bool|Nullable. It will be ignored if null. True if the residents of the Ejendom were informed of the extermination efforts.|
|OprettetAfBrugerId|GUID Reference|Nullable. It will be ignored if null.|
|OprettetFra|Datetime|Nullable. It will be ignored if null.|
|OprettetTil|Datetime|Nullable. It will be ignored if null.|
|BekaempelseForetaget|Bool|Nullable. It will be ignored if null. Whether extermination efforts were carried out. When values were not added for properties Giftanvendelses and Bekaempelsestypes, you will normally set this value to False. If these properties do have values, you will want to set this value to True.|
|Ids|GUID Array|Return a specific set of Objects based on their Ids|
|Vejnavn|String|The name of the street of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Postnr|String|The zip code of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Husnr|String|The house number of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|HaandhaevelseGennemfoert|Bool|Is in UI known as “Håndhævelse gennemført”<br>Can take value TRUE or FALSE|
|Haandhaevelsestype|String|Is now in UI known as “Håndhævelsestype”<br>When a reprimand was given by the municipality to the Bekæmpelsesfirma or R2-bekæmper. Possible values:<br>- Henstilling<br>- Forvarsel om påbud<br>- Påbud|
|PaabudstypeIds|GUID Reference|When a paabud was given by the municipality to the Bekæmpelsesfirma or R2-bekæmper. Must not be set by Bekæmpelsesfirma or R2-bekæmper. Retrieve the possible values using the method: ReadPaabudstyper. If it has value(s) then all Rotteanmeldelse records with these IPaabudstypeIDs registered will be returned as result of query.|
|RotteObserveretIds|GUID Reference|The possible values to the question of what type of rat sighting there was. Retrieve the possible values using the method: ReadRotterObserveret<br>If it has value(s) then all Rotteanmeldelse records with these RotteObserveretIDs registered will be returned as result of query.|
|AarsagIds|GUID Reference|The probable reason that the rat infestation occured. Retrieve the possible values using the method: ReadAarsager<br>If it has value(s) then all Rotteanmeldelse records with these AarsagIDs registered will be returned as result of query.|
|GiftIds|GUID Reference|Poison used. Retrieve the possible values using the method: ReadGift. If it has value(s) then all Rotteanmeldelse records with these GiftIDs registered will be returned as result of query.|
|BekaempelsestypeIds|GUID Reference|The ways in which rats were exterminated for this Rotteanmeldelse. Retrieve the possible values using the method: ReadBekaempelsestyper. If it has value(s) then all Rotteanmeldelse records with these BekaempelsestypeIDs registered will be returned as result of query.|
|DyrIds|GUID Reference|If it has value(s) then all Rotteanmeldelse records with these DyrIDs registered will be returned as result of query. Retrieve the possible values using the method: ReadDyr|
|OutsideMinMax|Bool|Nullable. It will be ignored if null. When TRUE, only Rotteanmeldelse records are returned where there exists GiftAnvendelse records, where [GiftAnvendelse].[Maengde] (for the GiftID in question) is less than [Gift].[Minimumsvaerdi] OR more than [Gift].[Maksimumsvaerdi]. When FALSE, only Rotteanmeldelse records where there exists GiftAnvendelse records, where [GiftAnvendelse].[Maengde] (for the GiftID in question) is more than [Gift].[Minimumsvaerdi] AND less than [Gift].[Maksimumsvaerdi].|
|ZoneIds|GUID Reference|If it has value(s) then all Rotteanmeldelse records with these ZoneIDs registered will be returned as result of query. Retrieve the possible values using the method: ReadZone|
|EjendomtypeIds|GUID Reference|If it has value(s) then all Rotteanmeldelse records with these IEjendomstypeIDs] registered will be returned as result of query. Retrieve the possible values using the method:ReadEjendomstyper|
|Afloebsforholds|Array|Code List can be found here: https://teknik.bbr.dk/kodelister/0/1/0/Afloebsforhold|
|Bekaempelsesudfoerende|Enum|This value decides who the Rotteanmeldelse belongs to. Possible values are:<br>- “Kommunal bekæmpelse - bekæmpelsesfirma”<br>- “Kommunal bekæmpelse - eget personale”<br>- “Privat bekæmpelse (R1-autorisation)”<br>- “Privat bekæmpelse (R2-autorisation)”|
|IsLightweight|Bool|When set to True, the returned output objects will include just a limited number of attributes. The chosen attributes are those that make sense to show as list columns, i.e. the information that makes it possible to find the specific Rotteanmeldelse that user is looking for.|
|IsCompleted|Bool|Set to True if you only want returned Rotteanmeldelser where Afslutningsdato is not NULL.<br>Set to False  if you only want returned Rotteanmeldelser where Afslutningsdato = NULL.|
|OprettetAfKommunen|Bool|If you only want Rotteanmeldelser created by the municipality you set value to TRUE. If you only want Rotteanmeldelser created by others than the municipality, you set it to FALSE.|
|BekaempelsesfirmaType|Enum|Return only Rotteanmeldelse” that are registered as being carried out by Bekæmpelsesfirma or-R2 bekæmper. Possible enumerations to use are:<br>- R1<br>- R2|
|IncludeOnlyDisabledRotteanmeldelse|Bool|When set to TRUE, you will only get returned Rotteanmeldelser that have been delegated to another owner (Myndighed or Bekæmpelsesfirma) from an R2-bekæmper and can now no longer be edited.
Please read more under the method: CreateParentRotteanmeldelse|
|IncludeOnlyParentRotteanmeldelse|Bool|When set to TRUE, you will only get returned Rotteanmeldelser that replaced/took over the redelegated Rotteanmeldelser. Please read more under the method: CreateParentRotteanmeldelse|
|Autorisationsnummer|String|It is possible to register “autorisationsnummer” of the “bekæmper” on every Rotteanmeldelse. This field makes it possible to filter by this value. Works only with exact matches.|
|ReturnedGiftIds|GUID Reference|Poison used. Retrieve the possible values using the method: ReadGift. If it has value(s) then all Rotteanmeldelse records with these GiftIDs registered will be returned as result of query.|
|AtLeastOneGiftReturnedGreaterThanZero|Bool|Set TRUE to only return Rotteanmeldelse where there is at least one related [RotteanmeldelseGiftReturned] where Maengde>0|
|NoReturnedGiftButAtLeaseOneInUsed|Bool|Set TRUE to only return Rotteanmeldelse where there is related  [RotteanmeldelseGiftReturned] but all with Maengde=0|
|AllReturnedGiftsAreEmpty|Bool|Set TRUE to only return Rotteanmeldelse there are no related [RotteanmeldelseGiftReturned] but at least 1 or more related [RotteanmeldelseGiftAnvendelse] objects|
|PageInfo - PageSize|Ushort|Use these properties to get results returned as pages. PageSize is the number of items per page. PageNum is the page number you will look at.|
|PageInfo - PageNum|Ushort|_As above_|
|SortingInfo - Property|Enum|Offers us to choose the sorting we get Rotteanmeldelser. Works together with paging, so you can manage showing Rotteanmeldelser in Service Provider systems without the need to store them locally. Property Enums:<br>- OrderByAnmeldelsesdato<br>- OrderByAfslutningsdato<br>- OrderByVejnavn<br>Direction:<br>- “ASC” - get in ascending order<br>- “DESC” - get in descending order|
|SortingInfo - Direction|Enum|_As above_|
|ManglerAccept|Bool|Set to True, if you only want to return Rotteanmeldelser, that were redelegated but not yet accepted.
Please read more under the method: CreateParentRotteanmeldelse|
|UpdatedAfterDateTime|Datetime|Søgning efter sikringsordninger der er oprettet eller opdateret efter denne dato.|
|UpdatedUntilDateTime|Datetime|Søgning efter sikringsordninger der er oprettet eller opdateret før denne dato.|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|ID|Guid|Unique identifier|
|IsIndendoers|Bool|Proposed UI title: “Observationssted”<br>Displayed as two options in the UI<br>- “Indendørs” (True)<br>- “Udendørs” (False)|
|RoegProeveForetaget|Bool|Whether a smoke test (“røgprøve”) was carried out for the Rotteanmeldelse. Not relevant for R2-bekæmpere.|
|BekaempelseForetaget|Bool|Whether extermination efforts were carried out. When values were not added for properties Giftanvendelses and Bekaempelsestypes, you will normally set this value to False. If these properties do have values, you will want to set this value to True.|
|BeboereInformeret|Bool|True if the residents of the Ejendom were informed of the extermination efforts.|
|Anmeldelsesdato|Datetime|The date the rat sighting was first observed. Required value for all Rotteanmeldelse.|
|Afslutningsdato|Datetime|The date the rat extermination effort was completed. This value can be null for Rotteanmeldelser from Bekæmpelsesfirmaer and R2-bekæmpere, since they are allowed to save draft or ongoing work. Municipalities must although always add this date since they are required to only commit Rotteanmeldelser that are completed.|
|Position: Point|Point {<br>X: double<br>Y: double}<br>|When the actual location where the extermination of the rat took place differents from the position of the Ejendom (as per the coordinates retrieved from DAWA), then Service Provider should insert the values here.
Geospatial position identified by x and y coordinates.|
|Koordinatsystem|Int|The Coordinate System identifies the system used to interpret the coordinates. Possible values are:<br>- 32632 - UTM 32N (ETRS89)<br>- 25832 - Standard (25832)<br>- 3857 - Web Marcator<br>- 4322 - Lat/lon (DD)|
|Bemaerkning|String|Free text field for comments from the Municipality. Will not be extracted when method is called made by Bekaempelsesfirma or Bekaemper.|
|BFBemaerkning|String|Free text field for comments from Bekaempelsesfirma or Bekaemper.|
|IngenRoegproeveAarsag|GUID Array|Only used when RoegProeveForetaget = FALSE.<br>The reason that no smoke test was carried out. Options presented as a single select dropdown. Retrieve the possible values using the method: ReadIngenRoegProeveAarsager|
|IngenBekaempelseAarsag|GUID Array|The reason why no extermination effort was carried out.
Retrieve the possible values using the method: ReadIngenBekaempelseAarsager|
|Dyr|GUID Reference|If it has value(s) then all Rotteanmeldelse records with these DyrIDs registered will be returned as result of query. Retrieve the possible values using the method: ReadDyr|
|FindesRotter|Bool|A bool to quickly deduce if the type of Dyr found on the Rotteanmeldelse was a rat|
|Bekaempelsesfirma|GUID Reference|Retrieve the possible values using the method: SearchBekaempelsesfirma|
|Bekaempelsestypes|GUID Array|The ways in which rats were exterminated for this Rotteanmeldelse. Retrieve the possible values using the method: ReadBekaempelsestyper|
|HaandhaevelseGennemfoert|Bool|Is in UI known as “Håndhævelse gennemført”<br>Will return either TRUE or FALSE. When TRUE, values will also exist for Haandhaevelsestype and Paabudstype (at least or newer data)|
|Haandhaevelsestype|Enum|Is now in UI known as “Håndhævelsestype”<br>When a reprimand was given by the municipality to the Bekæmpelsesfirma or R2-bekæmper. Must not be set or seen by Bekæmpelsesfirma or R2-bekæmper. Allowed values are:<br>- Henstilling<br>- Forvarsel om påbud<br>- Påbud<br>From Version 20.2, this field can only and must be given value when {HaandhaevelsesGennemfoert} is TRUE|
|Paabudstypes|GUID Array Reference|Is now in UI known as “Håndhævelseskategorier”<br>When a reprimand of sorts was given by the municipality to the Bekæmpelsesfirma or R2-bekæmper. Must not be set or seen  by Bekæmpelsesfirma or R2-bekæmper. Retrieve the possible values using the method: ReadPaabudstyper.<br>From Version 20.2, this field can only and must be given value when {HaandhaevelsesGennemfoert} is TRUE.|
|Paabudstypes|GUID Array|When a paabud was given by the municipality to the Bekæmpelsesfirma or R2-bekæmper. Must not be set by Bekæmpelsesfirma or R2-bekæmper. Retrieve the possible values using the method: ReadPaabudstyper|
|RotterObserverets|GUID Array|The possible values to the question of what type of rat sighting there was. Retrieve the possible values using the method: ReadRotterObserveret.<br>The possible values to the question of what type of rat sighting there was. Retrieve the possible values using the method: ReadRotterObserveret.|
|Aarsags|GUID Array|The probable reason that the rat infestation occured. Retrieve the possible values using the method: ReadAarsager|
|GiftAnvendelses {Gift Object}|Maengde: Double|Amount of poison used|
|GiftAnvendelses {Gift Object}|Maaleenhed: String|The measurement unit of the above specified amount. This will always be kilogram since it was decided recently to fix the unit to this, so Service Providers can simplify their integration by simply hardcoding the unit of measurement.|
|GiftAnvendelses {Gift Object}|Gift: GUID Reference|Poison used. Retrieve the possible values using the method: ReadGift|
|GiftAnvendelses {Gift Object}|Gifttype: GUID Reference|The categorization of the poison. Retrieve the possible values using the method: ReadGifttyper|
|GiftAnvendelses {Gift Object}|Dato: Datetime|The date that this instance of Poison was used.|
|GiftReturned (Object)|Maengde: Double|Amount of poison returned|
|GiftReturned (Object)|Gift: GUID Reference|Poison returned. Retrieve the possible values using the method: ReadGift|
|GiftReturned (Object)|GiftType: GUID Reference|The categorization of the poison. Retrieve the possible values using the method: ReadGifttyper|
|Opfoelgningsdatoer|Datetime Array|Past or future dates where the Rotteanmeldelse was visited or is planned to be visited again.|
|IsTilsyn|Bool|Is set to True of the Rotteanmeldelse was the outcome of a Tilsyn/Kampagne.|
|Bekaempelsesudfoerende|String|This value decides who the Rotteanmeldelse belongs to. Possible values are:<br>- “Kommunal bekæmpelse - bekæmpelsesfirma”<br>- “Kommunal bekæmpelse - eget personale”<br>- “Privat bekæmpelse (R1-autorisation)”<br>- “Privat bekæmpelse (R2-autorisation)”|
|Bekaemper|String|A rotteanmeldelse must always be tagger with either a value for Bekaemper (name) and/or autorisationsnummer. To learn more about autorisationsnummer, please contact https://mab.mst.dk/.|
|Autorisationsnummer|String|_As above_|
|LatestBekaempelse|Datetime|The date when the user had last visited the site of the “anmeldelse”. We find this via most recent “opfølgningsdato”, most recent “anmeldeldelsesdato”, most recent “afslutningsdato”, or most recent “bekæmpelse med gift” on the “anmeldelse”.|
|HasNotification|Bool|Set to TRUE to get returned Rotteanmeldelse that have related notifications. The notifications can then be retrieved using the method: SearchNotification|
|MunicipalityIsLocked|Bool|TRUE if the municipality where the Rotteanmeldelse was carried out has closed the year within which the “anmeldelsesdato” takes place.|
|DocumentLinks|Array of Strings|Array of document links that belong to the Rotteanmeldelse|
|Ejendom|Ejendomsnummer: int|A property number that can be found via DAWA. Is combined with MunicipalityCode to form a distinct identity.|
|Ejendom|Vejnavn: String|The name of the street of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom|Vejkode: String|A street code that can be found via DAWA. Is combined with Husnr and Postnr to form a distinct identity.|
|Ejendom|Husnr: String|The house number of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom|Postnr: Int|The zip code of the Ejendom. Should be exactly formatted as in DAWA to ensure the system will accept it.|
|Ejendom|Ejendomstype2: Enum|Enum for type of “Ejendom” - is a required value but since it is a recently added Property, many older Ejendom objects will be missing this value. Possible values are: <br>- ”Tilsynspligtig ejendom”<br>- ”Beboelsesejendom”<br>- ”Fødevarevirksomhed”<br>- ”Anden industri”<br>- ”Kommunal institution m.v.”<br>- ”Privat-, statslig- eller regional institution m.v.”<br>- ”Andet”|
|Ejendom|Side: String|Typically used to state more detailed address information like apartment number. In Denmark, often in the format “2. tv.”|
|Ejendom|Bemaerkninger: string|Free text field for comments|
|Ejendom|Free text field for comments|Retrieve the possible values using the method: ReadMyndigheder|
|Ejendom|Position: Point|Geospatial position of the Ejendom identified by x and y coordinates.|
|Ejendom|Koordinatsystem: int|The Coordinate System identifies the system used to interpret the coordinates. Possible values are:<br>- 32632 - UTM 32N (ETRS89)<br>- 25832 - Standard (25832)<br>- 3857 - Web Marcator<br>- 4322 - Lat/lon (DD)|
|Ejendom|Zone: GUID Reference|Retrieve the possible values using the method: ReadZone|
|Ejendom|Ejendomstype: GUID Reference|Retrieve the possible values using the method: ReadEjendomstyper|
|Ejendom|Afloebsforhold: Int|Code List can be found here: https://teknik.bbr.dk/kodelister/0/1/0/Afloebsforhold|
|RotteanmeldelseRef|Id: Guid|Guid of the parent or child Rotteanmeldelse. Please see more on how this is set with method CreateParentRotteanmeldelse|
|RotteanmeldelseRef|Navn: String|Name of the parent or child Municipality, Bekæmpelsesfirma or R2-bekæmper.|
|RotteanmeldelseRef|Cvr: String|CVR of the parent or child Municipality, Bekæmpelsesfirma or R2-bekæmper. Unique and not null or empty; 8 digit string.|
|RotteanmeldelseRef|IsParent: Bool|True when the relationship is one to a parent. False when the relationship is to a child.|
|RotteanmeldelseRef|NeedsAcceptance: Bool|Is set to TRUE if the user needs to accept or reject this Rotteanmeldelse before working on it. To learn more on how this works, please read the descriptions of the methods: <br>- RejectParentRotteanmeldelse<br>- AcceptParentRotteanmeldelse|
|AuditInformation|Id: Guid|Information of the users who have edited the object over time.|
|AuditInformation|Navn: String|Information of the users who have edited the object over time.|
|AuditInformation|Email: String|Information of the users who have edited the object over time.|
|AuditInformation|Dato: Datetime|Information of the users who have edited the object over time.|
|IsSmiley|Bool|When TRUE, it means that there on the address of this Rotteanmeldelse, exists a company which is subject to Fødevarestyrelsen’s “smileyordning”.|
|IsDeleted|Bool|True when object is deleted and should be excluded from active data.|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: DeleteRotteanmeldelse
A simple method that updates a [Rotteanmeldelse] record and sets [IsDeleted]=True. This method is called with a Rotteanmeldelse Id.

**Business Rules**
* You can only use it with Rotteanmeldelse that are not already deleted.
* You can only delete those Rotteanmeldelse that belong to same authority.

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
|ErrorMessage|String|- General error message.<br>- Unknown Rotteanmeldelse ID: {RotteanmeldelseID} does not exist in [Rotteanmeldelse]. [ID_Rotteanmeldelse]<br>- Illegal Myndighed Delete: IF user does NOT have the Web Service Right ”DeleteRotteanmeldelseAllMunicipalityRights” AND [Ejendom].[ID_Myndighed] of the Rotteanmeldelse being deleted is NOT the same as in the users token, THEN user does not have the right to update the Rotteanmeldelse<br>- Year Already Closed Delete: If db value [Rotteanmeldelse].[Afslutningsdato] for the Myndighed of the Rotteanmeldelse being deleted (see Myndighed via [Ejendom].[ID_Myndighed]) is in the same year and myndighed as an Indberetning (see year from column [Indberetning].[Aar] and Myndighed from [Indberetning].[ID_Myndighed]), THEN give an error if the [Status] of the indberetning is equal to 1 (Indberettet) OR 2 (Godkendt)|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: RestoreRotteanmeldelse
A simple method that updates a [Rotteanmeldelse] record and sets [IsDeleted]=False. This method is called with an Rotteanmeldelse Id.

**Business Rules**
* Must be used with a deleted Rotteanmeldelse.

**Input Object**
|Properties|Type|Note|
|--|--|--|
|ID|Guid|Id of the Rotteanmeldelse that you want restored.|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message.<br>- Unknown Rotteanmeldelse ID: {RotteanmeldelseID} does not exist in [Rotteanmeldelse]. [ID_Rotteanmeldelse]<br>- Illegal Myndighed Restore: IF user does NOT have the Web Service Right ”RestoreRotteanmeldelseAllMunicipalityRights” AND [Ejendom].[ID_Myndighed] of the Rotteanmeldelse being restored is NOT the same as in the users token, THEN user does not have the right to restore the Rotteanmeldelse<br>- Year Already Closed Restore: If db value [Rotteanmeldelse].[Afslutningsdato] for the Myndighed of the Rotteanmeldelse being restored (see Myndighed via [Ejendom].[ID_Myndighed]) is in the same year and myndighed as an Indberetning (see year from column [Indberetning].[Aar] and Myndighed from [Indberetning].[ID_Myndighed]), THEN give an error if the [Status] of the indberetning is equal to 1 (Indberettet) OR 2 (Godkendt)|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: PutDocument
Add Rotteanmeldelse’s documents to blob storage.

**Business Rules**
* Document will be placed in blob storage (Azure document)
* Each document will have a unique ID and reference Rotteanmeldelse Id, all those information will be save in local DB system

**Input Object**
|Properties|Type|Note|
|--|--|--|
|RotteanmeldelseId|Guid|The Rotteanmeldelse you will add a document to|
|FileName|String|The name of the file|
|Title|String|The document’s name as identified in the UI.|
|Description|String|Description of file|
|Extension|String|Type of file e.g. png, doc, ...|
|FileContent|Byte []|The actual file|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message.<br>- Rotteanmeldelse Document Is Null: if requested document is null<br>- File Content Is Null: if file content in request is null|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: GetDocumentsByRotteanmeldelseId
This method gets all documents’s content that belong to a specific Rotteanmeldelse.

**Business Rules**
* N/A

**Input Object**
|Properties|Type|Note|
|--|--|--|
|RotteanmeldelseId|Guid|The Rotteanmeldelse that you want files from|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier of file|
|Title|String|The name of the file|
|FileName|String|The document’s name as identified in the UI.|
|Extension|String|Type of file e.g. png, doc, ...|
|Description|String|Description of file|
|FileDateTime|Datetime|The date of the file|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: GetDocument
This method is used to get a specific document’s content of a specific Rotteanmeldelse.

**Business Rules**
* RotteanmeldelseId and DocumentId are both required

**Input Object**
|Properties|Type|Note|
|--|--|--|
|RotteanmeldelseId|Guid|The Rotteanmeldelse that you want a file from|
|DocumentId|Guid|The specific file you want|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Content|Byte[]|The actual file|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- RotteanmeldelseId is empty<br>- DocumentId  is empty|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: GetDocumentInfo
This method is used to get information of a document. Returned information is described in the output object.

**Business Rules**
* N/A

**Input Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier of file|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier of file|
|Title|String|The name of the file|
|FileName|String|The document’s name as identified in the UI.|
|Extension|String|Type of file e.g. png, doc, ...|
|Description|String|Description of file|
|FileDateTime|Datetime|The date of the file|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: CreateParentRotteanmeldelse
One of the new features of the system is that R2-bekæmpere can request municipalities or bekæmpelsesfirmaer to take over their Rotteanmeldelser. The slightly misleading name of this method (which could perhaps also have been called “DelegateRotteanmeldelse”) reveals that the act of redelegating an “anmeldelse” is done by creating a new one belonging to the entity to take it over. The reason for this is to “freeze” the history of what the R2-bekæmper already has done on the child Rotteanmeldelse. When the parent Rotteanmeldelse is created, a link between “child” and “parent” is maintained, which makes it possible to quickly know where to look up additional information. The “child” Rotteanmeldelse is seen as “disabled” and cannot be updated while it has a parent.

**Business Rules**
* Rotteanmeldelser can only be delegated to either a bekæmpelsesfirma OR the municipality where the address of the Rotteanmeldelse is in
* Rotteanmeldelser which have an “afslutningsdato” cannot be delegated
* Only R2-bekæmpere can delegate

**Input Object**
|Properties|Type|Note|
|--|--|--|
|RotteanmeldelseId|Guid|The Id of the “anmeldelse” that R2-bekæmper wishes to be taken over.|
|MyndighedId|Object Reference|Retrieve the possible values using the method: ReadMyndigheder|
|BekaempelsesfirmaId|Object Reference|The bekæmpelsesfirma that the R2-bekæmper wishes takes over the Rotteanmeldelse. Retrieve the possible values using the method: SearchBekaempelsesfirma|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- Unknown Child Rotteanmeldelse: when requested child Rotteanmeldelse is not existed in DB<br>- Rotteanmeldelse Is Already A Parent Rotteanmeldelse: when the requested child Rotteanmeldelse is already parent of other Rotteanmeldelse<br>- Child Rotteanmeldelse Already Has Parent: when child Rotteanmeldelse already taken over<br>- Child Rotteanmeldelse Already Has Afslutningsdato: when child<br>- Rotteanmeldelse already specify the Afslutningsdato<br>- Child Rotteanmeldelse Is Deleted<br>- Child Rotteanmeldelse Is Not Belong To Current User: when the Bekaempelsesfirma or Myndighed of current user is not same as Child Rotteanmeldelse<br>- Parent Rotteanmeldelse Has Neither Bekaempelsesfirma or Myndighed: when the request does not contains the BekaempelsesfirmaId or MyndighedId<br>- Parent Rotteanmeldelse Has Bekaempelsesfirma and Myndighed: when request contains both MyndighedId and BekaempelsesfirmaId<br>- Bekaempelsesfirma Of Parent Rotteanmeldelse Is Unknown: when request Bekaempelsesfirma  is not exist in DB<br>- Bekaempelsesfirma Of Parent Rotteanmeldelse Is R2<br>- Bekaempelsesfirma Of Parent Rotteanmeldelse Is Invalid: when the IsBekaempelsesfirma of Bekaempelsesfirma is false<br>- Myndighed Of Parent Rotteanmeldelse Is Unknown: when request Myndighed is not exists<br>- Parent Rotteanmeldelse Is Not From Child Rotteanmeldelse Myndighed: when requested Myndighed is not same as it child Rotteanmeldelse|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: RejectParentRotteanmeldelse
When R2-bekæmpere hand over a Rotteanmeldelse to either a municipality or a bekæmpelsesfirma, what in reality happens, is that a copy of that Rotteanmeldelse is created and assigned to the municipality or a bekæmpelsesfirma. Before they can start working on this new Rotteanmeldelse they although first need to accept or reject it. When rejecting it, the R2-bekæmper who gets it “returned” in fact just gets his earlier disabled Rotteanmeldelse activated again, while the new copy gets deleted.

**Business Rules**
* Only anmeldelse which are “parent” and have not yet been accepted or rejected can be used as input value for the method
* Only municipalities and bekæmpelsesfirmaer can use this method.

**Input Object**
|Properties|Type|Note|
|--|--|--|
|RotteanmeldelseId|Guid|Id of the Rotteanmeldelse to reject. Must be one where NeedsAcceptance = TRUE.|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- Current User Not Owned Rotteanmeldelse: when the request Rotteanmeldelse is not belong to the Bekaempelsesfirma or Mydighed of current user<br>- Rotteanmeldelse Has Been Accepted/Rejected: when the request Rotteanmeldelse has already been accepted or rejected|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors|

# Method: AcceptParentRotteanmeldelse
When R2-bekæmpere hand over a Rotteanmeldelse to either a municipality or a bekæmpelsesfirma, what in reality happens, is that a copy of the Rotteanmeldelse is created and assigned to the municipality or a bekæmpelsesfirma. Before they can start working on this new Rotteanmeldelse they although first need to accept or reject it. When accepting it, they can start working on it as any other Rotteanmeldelse.

**Business Rules**
* Only anmeldelse which are “parent” and have not yet been accepted or rejected can be used as input value for the method
* Only municipalities and bekæmpelsesfirmaer can use this method.

**Input Object**
|Properties|Type|Note|
|--|--|--|
|RotteanmeldelseId|Guid|The Rotteanmeldelse that you want to accept taking over. Must be one where NeedsAcceptance = TRUE|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- Current User Not Owned Rotteanmeldelse: when the request Rotteanmeldelse is not belong to the Bekaempelsesfirma or Mydighed of current user<br>- Rotteanmeldelse Has Been Accepted/Rejected: when the request Rotteanmeldelse has been accepted or rejected|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: GetPagedRotteanmeldelse
The GetPagedRotteanmeldelse method is used to support pagination function. Rotteanmeldelse is now being retrieved page by page with page size included in the request.

**Business Rules**
* This method is called with a RotteanmeldelseSearch. The search structure will use just those attributes where value is not null. Between all attributes there is ”AND” clauses; exception is within the attributes that take arrays of IDs (e.g. PaabudID, RotterObserveretID, etc.) – within each ID in these arrays is ”OR” clauses.
* The result is limited up to 2000 records.
* This method includes a very limited view of the Rotteanmeldelse intended for list view. Was specifically made for the new bekæmper web site introduced in 2019.

**Input Object**
Identical to Input Object of method: SearchRotteanmeldelse

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Total|Int|Total number of results for query|
|Result - List|Array|Paged View|
|OprettetDato|Datetime|Date the Rotteanmeldelse was created|
|IsDeleted|Bool|Set to Null to ignore filter<br>Set to True to only return deleted Objects<br>Set to False to only return non deleted Objects|
|Bekaemper|String|A rotteanmeldelse must always be tagger with either a value for Bekaemper (name) and/or autorisationsnummer. To learn more about autorisationsnummer, please contact https://mab.mst.dk/.|
|Autorisationsnummer|String|_As above_|
|RotteanmeldelseRef|Id: Guid|Guid of the parent or child Rotteanmeldelse. Please see more on how this is set with method CreateParentRotteanmeldelse|
|RotteanmeldelseRef|Navn: String|Name of the parent or child Municipality, Bekæmpelsesfirma or R2-bekæmper.|
|RotteanmeldelseRef|Cvr: String|CVR of the parent or child Municipality, Bekæmpelsesfirma or R2-bekæmper. Unique and not null or empty; 8 digit string.|
|RotteanmeldelseRef|IsParent: Bool|True when the relationship is one to a parent. False when the relationship is to a child.|
|RotteanmeldelseRef|NeedsAcceptance: Bool|Is set to TRUE if the user needs to accept or reject this Rotteanmeldelse before working on it. To learn more on how this works, please read the descriptions of the methods: RejectParentRotteanmeldelse, AcceptParentRotteanmeldelse|
|DocumentLinks|Array|Array of document links that belong to the Rotteanmeldelse|
|LatestBekaempelse|Datetime|Autogenerated Date. The latest Rotteanmeldelse.Gift Dato or Rotteanmeldelse.Opfoelgningsdato or Rotteanmeldelse.Anmeldelsesdato on the Rotteanmeldelse. Used to show latest activity on the Rotteanmeldelse.|
|HasNotification|Bool|Whether the Rotteanmeldelse has any related notifications.|
|MunicipalityIsLocked|Bool|Whether the Rotteanmeldelse belongs to a Indberetning and Year that is locked for further editing. Tell us if we should disabled the Rotteanmeldelse in the UI. Only disable though, if the Rotteanmeldelse already has an Afslutningsdato.|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: GetRotteanmeldelseGiftAnvendelseHistory
The GetRotteanmeldelseGiftAnvendelseHistory method is used to retrieve log of historical changes that has been done to Giftanvendelse objects on the Rotteanmeldelse.

**Business Rules**
* Only non-private users can use this method (i.e. only users belonging to municipality, DMP or MST)
* If user is not authorized then message "Du har ikke adgang til at bruge denne metode."
* If RotteanmeldelseId is unknown "RotteanmeldelseID findes ikke."

**Input Object**
|Properties|Type|Note|
|--|--|--|
|RotteanmeldelseId|Guid|The Rotteanmeldelse that you want log for|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|RotteanmeldelseGiftAnvendelseHistory|Object|Logged item with date and user who did it|
|RotteanmeldelseGiftAnvendelseHistoryItem|Object|Details of the change using {GiftAnvendelses object}|

# Method: GetRotteanmeldelseBFBemaerkningHistory
The GetRotteanmeldelseBFBemaerkningHistory method is used to retrieve log of historical changes that has been done to BFBemaerkning objects on the Rotteanmeldelse.

**Business Rules**
* Only non-private users can use this method (i.e. only users belonging to municipality, DMP or MST)
* If user is not authorized then message "Du har ikke adgang til at bruge denne metode."
* If RotteanmeldelseId is unknown "RotteanmeldelseID findes ikke."

**Input Object**
|Properties|Type|Note|
|--|--|--|
|RotteanmeldelseId|Guid|The Rotteanmeldelse that you want log for|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|RotteanmeldelseId|UID|Rotteanmeldelse the log item belongs to|
|BFBemaerkning|Text|Updated message|
|AendretAfBrugerID|UID|User who made the change|
|AndretDato|Datetime|Date and time the change was made|
The list of methods on the following pages are only for DMP internal use. Third party system providers, who wish to integrate with the Rotter system, will not have access to any of the methods listed on this page.

# Method: SetStatusIndberettet
A simple method that updates a [Indberetning] record and sets [Status]=1.

**Business Rules**
* This method is called with an Indberetning Id and a string Kommentar

**Input Object**
|Properties|Type|Note|
|--|--|--|
|ID|Guid|Indberetning that user wants to change|
|Comment|String|Comment on the status change|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- Unknown Indberetning ID: If {IndberetningID} does not exist in [Indberetning]. [ID_Indberetning]<br> -Illegal Myndighed Set Status Indberettet: IF user does NOT have the Web Service Right ”SetStatusIndberettetAnyMunicipalityRights” AND [Indberetning].[ID_Myndighed] of the Indberetning being restored is NOT the same as in the users token, THEN user does not have the right to Set status to ’Indberettet’ (=1) for the Indberetning.<br>- Illegal Status Change Set Status Indberettet: User is only allowed to use the method on [Indberetning] records where Status=0<br>- Lack Required Fields: If any of the fields as specified in the de-scription table for InputObject Indberetning is missing (see rules in column [I] shown in chapter UpdateIndberetning wrt Input Object), then give an error message as well as list the lacking field(s).|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: SetStatusGodkendt
A simple method that updates a [Indberetning] record and sets [Status]=2

**Business Rules**
* This method is called with an Indberetning Id and a string Kommentar

**Input Object**
|Properties|Type|Note|
|--|--|--|
|ID|Guid|Indberetning that user wants to change|
|Comment|String|Comment on the status change|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- Unknown Indberetning ID: If {IndberetningID} does not exist in [Indberetning]. [ID_Indberetning]<br>- Illegal Status Change Set Status Godkendt: User is only allowed to use the method on [Indberetning] records where Status=1|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: 
A simple method that updates a [Indberetning] record and sets [Status]=0.

**Business Rules**
* This method is called with an Indberetning Id and a string Kommentar

**Input Object**
|Properties|Type|Note|
|--|--|--|
|ID|Guid|Indberetning that user wants to reject|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- Unknown Indberetning ID: If {IndberetningID} does not exist in [Indberetning]. [ID_Indberetning]<br>- Illegal Status Change Set Status Afvist: User is only allowed to use the method on [Indberetning] records where Status=1 or 2|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: UpdateIndberetning
The UpdateIndberetning method will be used to both create and edit Indberetning objects.

**Business Rules**
* This method is called with IndberetningUpdate object.
* If the identifier of the Indberetning business object is set to GUID.EMPTY, then it means that the method will create a new Indbe-retning. If the value is different from GUID.EMPTY, then the method will look to update an existing object. Whenever the method is used, the response will include the IndberetningID as well as ServiceResult. It is expected that applications using the web service will save the Indbe-retningID together with the object so as to later be able to update the object – as well as to ensure that the object was properly updated via the service.
* There is a special treatment for unknown {Indbe-retning}.{BekaempelsesmiddelLeverandoer}.{BekaempelsesfirmaCVR}, {Indberetning}.{GiftanvendelseBekaempelsesfirma}.{BekaempelsesfirmaCVR}
If the CVR is legal (8 digit number and does not exist in [Bekaempelsesfirma] table, then:<br>
a. Create new [Bekaempelsesfirma] record; Set:<br>
_a.i.[Bekaempelsesfirma].[Navn] = ”Ukendt {0}” where {0} is now() datetime<br>_
_a.ii.[CVR]= {BekaempelsesfirmaCVR}<br>_
_a.iii.[IsBekaempelsesfirma]=True<br>_
_a.iv.[IsGiftLeverandoer]=False<br>_
_a.v.[Active]=False<br>_
b.Send email to all useres where [Bruger].[AdminInfoModtager]=True<br>
_b.i.Subject ”Ukendt CVR tilføjet Rottedatabasen”<br>_
_b.ii.Text ”Følgende ukendte CVR er tilføjet til Rottedatabasen: {0}” where {0} is the CVR of the new [Bekaempelsesfirma] record<br>_

**Input Object**
|Properties|Type|Note|
|--|--|--|
| ID | Guid | Unique. If it is GUID.EMPTY, a new record is to be created. |
| Aar | Int | The year for the Indberetning. |
| Bekaempelsesudfoerende | Int | This value decides who handles rat extermination in the municipality. Possible values are:<br>- “Kommunen”<br>- “Bekæmpelsesfirma”<br>- “Begge dele” |
| BekaempelsesfirmaId | Guid | Referenced Bekaempelsesfirma if value chosen in Bekaempelsesudfoerende was 2 or 3.
Retrieve the possible values using the method: SearchBekaempelsesfirma |
| BekaempelsesfirmaCvr | String | Referenced Bekaempelsesfirma if value chosen in Bekaempelsesudfoerende was 2 or 3. |
| AnsvarligNavn | String | The name of the person responsible for the Indberetning. |
| AnsvarligTelefon | String | The phone number of the person responsible for the Indberetning. |
| AnsvarligEmail | String | The email of the person responsible for the Indberetning. |
| OrienteringAfBorgere | Bool | Whether citizens have been informed of the work. |
| OrienteringBegrundelse | String | Reason that citizens have NOT been informed. |
| HandlingsplanRevideret | Bool | Whether an action plan has been updated for the Myndighed for the Year. |
| HandlingsplanRevisionsDato | Datetime | The date the action plan was last updated. |
| HandlingsplanLink | String | A link for the action plan. |
| HandlingsplanOpkraevesGebyr | String | Information on whether citizens have to pay for the action plan. |
| KloakBekaempelse | String | Whether the Myndighed performs Kloakbekaempelse. |
| KloakUdfoerende | Int | Possible values:<br>- 1: Kommunen<br>- 2: Spildevandsforsyningsselskabet<br>- 3: Begge dele |
| KloakBetaler | Int | Possible values:<br>- 1: Kommunen<br>- 2: Spildevandsforsyningsselskabet<br>- 3: Begge dele |
| KloakAntalRottespaerer | Int | Statistical data |
| KloakAntalElektroniskeFaelder | Int | Statistical data |
| Firmakontraktsum | Decimal | Statistical data |
| KommunalBekaempelseSum | Decimal | Statistical data |
| IndkoebSum | Decimal | Statistical data |
| LoenudgifterSum | Decimal | Statistical data |
| AntalRottespaerer | Int | Statistical data |
| AntalKommunaleInstitutioner | Int | Statistical data |
| AntalInstitutionerMedRottespaerer | Int | Statistical data |
| AntalSikringsordninger | Int | Statistical data |
| AntalPaabudResistensstrategi | Int | Statistical data |
| AntalPaabudOplysningerOmGift | Int | Statistical data |
| AntalPaabudBygningsgennemgang | Int | Statistical data |
| AntalPaabudAndre | Int | Statistical data |
| Bemaerkning | String | Free text field |
| MyndighedId | Guid | Retrieve the possible values using the method: ReadMyndigheder |
| BekaempelsesmiddelLeverandoers | BekaempelsesfirmaId: Object Reference | Retrieve the possible values using the method: SearchBekaempelsesfirma. Offer only those where IsGiftleverandoer = TRUE. |
|  | BekaempelsesfirmaCvr: String | Unique and not null or empty; 8 digit string. |
| GiftAnvendelseBekaempelsesfirmas | Maengde: double | Amount of poison used |
|  | BekaempelsesfirmaId: Guid | Retrieve the possible values using the method: SearchBekaempelsesfirma |
|  | BekaempelsesfirmaCvr: string | Unique and not null or empty; 8 digit string. |
|  | GifttypeId: Guid | The categorization of the poison. Retrieve the possible values using the method: ReadGifttyper |
|  | GiftId: Guid | Retrieve the possible values using the method: ReadGift |
| TilsynspligtigeEjendomme | Int | Statistical data |
| RestriktionPrivatfirma | Bool | Statistical data |
| RestriktionPrivatErhverv | Bool | Statistical data |
| AntalPrivateInstitutioner | Int | Statistical data |
| AntalPrivateInstitutionerMedRottespaerer | Int | Statistical data |
| AntalRottespaererPaaPrivate | Int | Statistical data |
| AntalPrivateNejTilRottespaerer | Int | Statistical data |
| AntalPaabudSikringsordning | Int | Statistical data |
| AntalPaabudBekaempelse | Int | Statistical data |
| GiftAnvendelseKloaks | Maengde: double | Amount of poison used |
|  | Ansvarlig: int | Who was responsible for using the poison:<br>- 1: Kommunen<br>- 2: Spildevandsforsyningsselskabet|
|  | Gift: Metadata | Poison used. Retrieve the possible values using the method: ReadGift  |
|  | Gifttype: Metadata | The categorization of the poison. Retrieve the possible values using the method: ReadGifttyper |
|  | Gifttype: Metadata | The categorization of the poison. Retrieve the possible values using the method: ReadGifttyper |

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- Unknown Indberetning ID: If {IndberetningID} is not GUID.EMPTY and does not exist in [Indberetning]. [ID_Indberetning]<br>- Cannot Update Deleted Indberetning: User is trying to update a Indberetning object where [Indberetning].[IsDeleted]=1<br>- Illegal Myndighed Update (UPDATE CASE): IF user does NOT have the Web Service Right ”UpdateIndberetningAllMunicipalityRights” AND db value for existing [Indberetning].[ID_Myndighed] of the Indberetning db record (not value of InputObject) being updated is NOT the same as in the users token, THEN user does not have the right to update the Indberetning.<br>- Illegal Myndighed Update (GENERAL CASE): IF user does NOT have the Web Service Right ”UpdateIndberetningAllMunicipalityRights” AND attribute value for {Indberetning}.{MyndighedID} of the Indberetning InputObject (not value of existing database record) is NOT the same as in the users token, THEN user does not have the right to create/update the Indberetning.<br>- Doublet Aar Myndighed: If {Indberetning}.{Aar} is the same as another [Indberetning].[Aar] on the database (aside from itself of course) AND where this [Indberetning].[IsDeleted] = False, then the user is making a doublet Myndighed/Aar record, which should not be allowed<br>- Already Indleveret Cannot Be Updated: If [Indberetning].[Status]>0 then it cannot be edited<br>- Lack Required Fields: If any of the fields as specified in the de-scription table for InputObject Indberetning is missing (see rules in column [R] above), then give an error message as well as list the lacking field(s).<br>- Illegal Identifiers: Checks that all specified Foreign Keys are legal then give an error message as well as list the problem attribute(s).|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: SearchIndberetning
The method for SearchIndberetning is both used for search as well as read, since the method returns full Indberetning objects. If needing to just return all information for one Indberetning, you would this use the SearchIndberetning with just the ID of the Indberetning as filter (ensuring you just get this one object returned).

**Business Rules**
* This method is called with IndberetningSearch. The search structure will use just those attributes where value is not null. Between all attributes there are ”AND” clauses.
* If user does NOT have the role SearchIndberetningAllMunicipali-tyRights, then it does not return Indberetning records WHERE (Status>0 AND MunicipalityID != the municipality of the user in context)
* The result is limited up to 2000 records.

**Input Object**
|Properties|Type|Note|
|--|--|--|
| MyndighedId | Guid | Retrieve the possible values using the method: ReadMyndigheder |
| AarFrom | Int | Any value in this field will mean that only Indberetning from the same year or later will be returned. |
| AarTo | Int | Any value in this field will mean that only Indberetning from the same year or earlier will be returned. |
| Ids | Guid[] | If this has any value, the method just returns Indberetning objects matching these IDs. Other criteria will be ignored when this criteria is used. |
| MaxRecords | Int | The max number of records to be returned from the search. System may have a default if none is set by the System Provider to avoid unnecessary load on the database. |

**Output Object**
|Properties|Type|Note|
|--|--|--|
| Id | Guid | The unique identifier of the object. |
| Aar | Int | The year for the Indberetning. |
| Bekaempelsesudfoerende | Int | This value decides who handles rat extermination in the municipality. Possible values are:<br>- “Kommunen”<br>- “Bekæmpelsesfirma”<br>- “Begge dele”|
| Bekaempelsesfirma | Metadata | Referenced Bekaempelsesfirma if value chosen in Bekaempelsesudfoerende was 2 or 3. |
| AnsvarligNavn | String | The name of the person responsible for the Indberetning. |
| AnsvarligTelefon | String | The phone number of the person responsible for the Indberetning. |
| AnsvarligEmail | String | The email of the person responsible for the Indberetning. |
| OrienteringAfBorgere | Bool | Whether citizens have been informed of the work |
| OrienteringBegrundelse | String | Reason that citizens have NOT been informed. |
| HandlingsplanRevideret | Bool | Whether an action plan has been updated for the Myndighed for the Year. |
| HandlingsplanRevisionsDato | Datetime | The date the action plan was last updated |
| HandlingsplanLink | String | A link for the action plan. |
| HandlingsplanOpkraevesGebyr | String | Information on whether citizens have to pay for the action plan. |
| KloakBekaempelse | String | Whether the Myndighed performs Kloakbekaempelse. |
| KloakUdfoerende | Int | Possible values:<br>- 1: Kommunen <br>- 2: Spildevandsforsyningsselskabet<br>- 3: Begge dele |
| KloakBetaler | Int | Possible values:<br>- 1: Kommunen<br>- 2: Spildevandsforsyningsselskabet<br>- 3: Begge dele |
| KloakAntalRottespaerer | Int | Statistical data |
| KloakAntalElektroniskeFaelder | Int | Statistical data |
| Firmakontraktsum | Decimal | Statistical data |
| KommunalBekaempelseSum | Decimal | Statistical data |
| IndkoebSum | Decimal | Statistical data |
| LoenudgifterSum | Decimal | Statistical data |
| AntalRottespaerer | Int | Statistical data |
| AntalKommunaleInstitutioner | Int | Statistical data |
| AntalInstitutionerMedRottespaerer | Int | Statistical data |
| AntalSikringsordninger | Int | Statistical data |
| AntalPaabudResistensstrategi | Int | Statistical data |
| AntalPaabudOplysningerOmGift | Int | Statistical data |
| AntalPaabudBygningsgennemgang | Int | Statistical data |
| AntalPaabudAndre | Int | Statistical data |
| Bemaerkning | String | Free text field |
| MyndighedId | Guid | Retrieve the possible values using the method: ReadMyndigheder |
| BekaempelsesmiddelLeverandoers | List<Metadata> | Retrieve the possible values using the method: SearchBekaempelsesfirma (where IsGiftleverandoer=1) |
| GiftAnvendelseBekaempelsesfirmas | Maengde: Double | Amount of poison used |
|  | BekaempelsesfirmaId: Guid | Retrieve the possible values using the method: SearchBekaempelsesfirma |
|  | BekaempelsesfirmaCvr: String | Unique and not null or empty; 8 digit string. |
|  | GifttypeId: Guid | The categorization of the poison. Retrieve the possible values using the method: ReadGifttyper |
|  | GiftId: Guid | Retrieve the possible values using the method: ReadGift |
| AntalTilsyn | Int | Auto-calculated value that shows how many Tilsyn objects that are in the same Year and Myndighed as this Indberetning. |
| AntalRotteanmeldelser | Int | Auto-calculated value that shows how many Rotteanmeldelse objects that are in the same Year and Myndighed as this Indberetning. |
| TilsynspligtigeEjendomme | Int | Statistical data |
| RestriktionPrivatFirma | Bool | Statistical data |
| RestriktionPrivatErhverv | Bool | Statistical data |
| AntalPrivateInstitutioner | Int | Statistical data |
| AntalPrivateInstitutionerMedRottespaerer | Int | Statistical data |
| AntalRottespaererPaaPrivate | Int | Statistical data |
| AntalPrivateNejTilRottespaerer | Int | Statistical data |
| AntalPaabudSikringsordning | Int | Statistical data |
| AntalPaabudBekaempelse | Int | Statistical data |
| GiftAnvendelseKloaks | Maengde: Double | Amount of poison used |
|  | Ansvarlig: Int | Who was responsible for using the poison:<br>1: Kommunen<br>2: Spildevandsforsyningsselskabet |
|  | Gift: GiftMetadata | Poison used. Retrieve the possible values using the method: ReadGift  |
|  | Gifttype: Metadata | The categorization of the poison. Retrieve the possible values using the method: ReadGifttyper |
| OprettetAfBruger | AuditInformation | Information on the user that created this object. |
| AendretAfBruger | AuditInformation | Information on the user that last changed this object |
| StatusAendrings | AendretAfBruger: Object | Information on the user who changed the status for the related Indberetning object. |
|  | Kommentar: String | Any comment that was added with this change of status. Typically comments from the person sending in the Indberetning object to the one who needs to approve it. |
|  | Status: Integer | The status of the object. There are three possible states:<br>1: Kladde<br>2: Indberettet<br>3: Godkendt |
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: DeleteIndberetning
A simple method that updates a [Indberetning] record and sets [IsDeleted]=True

**Business Rules**
* N/A

**Input Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier of the record to be deleted|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: RestoreIndberetning
Restore a deleted Indberetning

**Business Rules**
* N/A

**Input Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Required|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- Unknown Indberetning ID: If {IndberetningID} does not exist in [Indberetning]. [ID_Indberetning]<br>- Illegal Myndighed Delete: IF user does NOT have the Web Service Right ”DeleteIndberetningAllMunicipalityRights” AND [Ejendom].[ID_Myndighed] of the Indberetning being deleted is NOT the same as in the users token, THEN user does not have the right to update the Indberetning<br>- Already Indleveret Cannot Be Deleted: If [Indberetning].[Status]>0 then it cannot be deleted|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: UpdateMinEjendom
The UpdateMinEjendom method will be used to both create and edit Ejendom objects

**Business Rules**
* This method is called with MinEjendomUpdate object.
* If the identifier of the Ejendom business object is set to GUID.EMPTY, then it means that the method will create a new Ejendom. If the value is different from GUID.EMPTY, then the method will look to update an existing object. Whenever the method is used, the response will include the MinEjendomID as well as ServiceResult. 

**Input Object**
|Properties|Type|Note|
|--|--|--|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- ?|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: 
This method ...

**Business Rules**
* This method ...

**Input Object**
|Properties|Type|Note|
|--|--|--|
|?|?|?|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- ?|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: 
This method ...

**Business Rules**
* This method ...

**Input Object**
|Properties|Type|Note|
|--|--|--|
|?|?|?|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- ?|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: 
This method ...

**Business Rules**
* This method ...

**Input Object**
|Properties|Type|Note|
|--|--|--|
|?|?|?|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- ?|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: 
This method ...

**Business Rules**
* This method ...

**Input Object**
|Properties|Type|Note|
|--|--|--|
|?|?|?|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- ?|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: 
This method ...

**Business Rules**
* This method ...

**Input Object**
|Properties|Type|Note|
|--|--|--|
|?|?|?|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- ?|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: 
This method ...

**Business Rules**
* This method ...

**Input Object**
|Properties|Type|Note|
|--|--|--|
|?|?|?|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- ?|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: 
This method ...

**Business Rules**
* This method ...

**Input Object**
|Properties|Type|Note|
|--|--|--|
|?|?|?|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- ?|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: 
This method ...

**Business Rules**
* This method ...

**Input Object**
|Properties|Type|Note|
|--|--|--|
|?|?|?|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- ?|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: 
This method ...

**Business Rules**
* This method ...

**Input Object**
|Properties|Type|Note|
|--|--|--|
|?|?|?|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- ?|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: 
This method ...

**Business Rules**
* This method ...

**Input Object**
|Properties|Type|Note|
|--|--|--|
|?|?|?|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- ?|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: 
This method ...

**Business Rules**
* This method ...

**Input Object**
|Properties|Type|Note|
|--|--|--|
|?|?|?|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- ?|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: 
This method ...

**Business Rules**
* This method ...

**Input Object**
|Properties|Type|Note|
|--|--|--|
|?|?|?|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- ?|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: 
This method ...

**Business Rules**
* This method ...

**Input Object**
|Properties|Type|Note|
|--|--|--|
|?|?|?|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- ?|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: 
This method ...

**Business Rules**
* This method ...

**Input Object**
|Properties|Type|Note|
|--|--|--|
|?|?|?|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- ?|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: 
This method ...

**Business Rules**
* This method ...

**Input Object**
|Properties|Type|Note|
|--|--|--|
|?|?|?|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- ?|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: 
This method ...

**Business Rules**
* This method ...

**Input Object**
|Properties|Type|Note|
|--|--|--|
|?|?|?|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- ?|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|
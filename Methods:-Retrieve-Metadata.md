The following page describes the different methods used for retrieving metadata used in connection with Rotteanmeldelse, Påbud, Sikringsordning, Tilsyn and Indberetning.

# Method: ReadMetadata
The method reads different metadata at once so that the user can avoid having to call each metadata method separately.

**Business Rules**
* When metadata is requested by an R2-bekæmper, he will get a more limited subset of metadata for some of the objects. Basically, for all metadata that has the IsR2 property, the objects where IsR2=False will not be returned.
* The different metadata that are returned for a lot of the different offered Read methods, with the exception of the {CountObjectUsage} proper-ty, that we do not want to return with this method to ease the load.

**Input Object**
|Properties|Type|Note|
|--|--|--|
|ForceRefresh|Bool|Optional.Forces reload of the current metadata from database instead of from server cache. This is relevant in a unique situation, where the R2-bekæmper gets registered directly in database on entering the site and we need to auto-insert his company to forms in the web site during the same session. Please do not use this setting unless you have this exact scenario.|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|AllMetadata|Array of views|Contains all relevant metadata from various methods, so that Service Provider does not need to call various metadata “get” methods to get all relevant metadata used for e.g. Rotteanmeldelse, Sikringsordning and Tilsyn. The out object contains the output you could get individually from the following methods. Please read the description of these methods to understand the output objects in more detail.<br>- ReadAarsager<br>- ReadBekaempelsesfirmaPaabudstyper<br>- ReadBekaempelsestyper<br>- ReadDyr<br>- ReadGift<br>- ReadGifttyper<br>- ReadIngenBekaempelseAarsager<br>- ReadIngenRoegProeveAarsager<br>- ReadMyndigheder<br>- ReadPaabudstyper<br>- ReadRotterObserveret<br>- ReadTilsynsresultater<br>- SearchBekaempelsesfirma (get all)<br>- ReadZoner<br>- ReadEjendomstyper<br>- ReadAarsagTyper|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: SearchBekaempelsesfirma
To search for and return both bekæmpelsesfirma, R2-bekæmpere and giftleverandører.

**Business Rules**
* N/A

**Input Object**
|Properties|Type|Note|
|--|--|--|
|Ids|Guid|Use when you want to return data for a specific bekæmpelsesfirma, R2-bekæmpere and giftleverandører based on their Ids|
|Navn|String|Insert part of the name and filter away any “bekæmpelsesfirma” where the part is not in their name|
|Cvr|String|Set the exact CVR of the “bekæmpelsesfirma” you want returned. Unique and not null or empty; 8 digit string.|
|IsBekaempelsesfirma|Bool|Nullable. It will be ignored if null. Set to true if you want Bekaempelsesfirma objects returned where IsGiftLeverandoer=True.|
|IsGiftleverandoer|Bool|Nullable. It will be ignored if null. Set to true if you want Bekaempelsesfirma objects returned where IsGiftLeverandoer=True.|
|IsR2|Bool|Set to TRUE if you only want R2-bekæmpere returned|

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique Identifier given to the object in the Rotte database.|
|Navn|String|Unique for the same type of data.|
|Adresse|String|Address|
|Cvr|String|Unique and not null or empty; 8 digit string.|
|FirmaLukketDato|Datetime|Date only. When the company close. If null, it has not closed.|
|IsBekaempelsesfirma|Bool|If this object is to be used in dropdowns where user can choose between Bekæmpelsesfirma objects (which is basically all places except for choice of Giftleverandoer on Indberetning), then set it to True|
|IsGiftleverandoer|Bool|If this object is to be used in the multi-select list on Indberetning of Giftleverandoer, then set it to True.|
|Aktiv|Bool|Whether the object is active. When not active it cannot be used as chosen reference value for new objects, but it can update existing objects and keeping reference to the value.|
|IsR2|Bool|When metadata is requested by an R2-bekæmper, he will get a more limited subset of metadata for some of the objects. Basically, for all metadata that has the IsR2 property, the objects where IsR2=False will not be returned.|
|ContactEmails|Array of strings|Array of emails of the bekæmpelsesfirma, R2-bekæmper or municipality that the logged in user belongs to.|
|ContactSMS|Array of strings|SMS Notifications not yet supported, so should not be used for now!<br>Array of phone numbers of the bekæmpelsesfirma, R2-bekæmper or municipality that the logged in user belongs to.|
|Opfoelgningsvarsel|Int|A number (from 0 to 6) specifying the number of days in advance that the user wants to be warned that he needs to do follow up visit on a Rotteanmeldelse.|
|OprettetAfBruger|AuditInfo {Id, Navn, Email, Dato}|Information on the user who created the object.|
|AendretAfBruger|AuditInfo {Id, Navn, Email, Dato}|Information on the user who updated the object.|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message<br>- Search Criteria Is Null|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: ReadMyndigheder
The method will be used to retrieve a complete list of Myndighed records.

**Business Rules**
* N/A

**Input Object**
|Properties|Type|Note|
|--|--|--|
|N/A|||

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier|
|Navn|String|Unique for the same type of data.|
|Cvr|String|Unique and not null or empty; 8 digit string.|
|IsKommune|Bool|It is only Myndighed of type Kommune on which can be registered Rottebekaempelse, Indberetning, etc. So to make this possible, this value should be set to True.|
|IsDeleted|Bool|An auto-calculated attribute that specifies whether this object can be deleted|
|Aktiv|Bool|Whether the object is active. When not active it cannot be used as chosen reference value for new objects, but it can update existing objects and keeping reference to the value.|
|MunicipalityCode|Int|Unique code of municipality. You can know all code via using method: ReadMyndigheder|
|ContactEmails|Array of strings|Array of emails of the bekæmpelsesfirma, R2-bekæmper or municipality that the logged in user belongs to.|
|ContactSMS|Array of strings|SMS Notifications not yet supported, so should not be used for now! Array of phone numbers of the bekæmpelsesfirma, R2-bekæmper or municipality that the logged in user belongs to.|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: ReadGifttyper
This method returns the complete list of [Gifttyper] records from the database.

**Business Rules**
* This method is called with no input. Calculated attributes (IsDelete and CountUsage) are also returned.

**Input Object**
|Properties|Type|Note|
|--|--|--|
|N/A|||

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier|
|Navn|String|Unique for the same type of data.|
|Index|Int|The order in which the object appears in a list. It must be unique and not null.|
|IsDelete|Bool|An auto-calculated attribute that specifies whether this object can be deleted|
|Aktiv|Bool|Whether the object is active. When not active it cannot be used as chosen reference value for new objects, but it can update existing objects and keeping reference to the value.|
|CountUsage|Int|Is an auto-calculated attribute that counts [GiftanvendelseRotteanmeldelse] records that contain the [ID_Gifttype].|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: ReadTilsynsresultater
This method returns the complete list of [Tilsynsresultater] records from the database.

**Business Rules**
* This method is called with no input. Calculated attributes (IsDelete and CountUsage) are also returned.

**Input Object**
|Properties|Type|Note|
|--|--|--|
|N/A|||

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier|
|Navn|String|Unique for the same type of data.|
|Index|Int|The order in which the object appears in a list. It must be unique for each object of the same type.|
|IsDelete|Bool|An auto-calculated attribute that specifies whether this object can be deleted|
|Aktiv|Bool|Whether the object is active. When not active it cannot be used as chosen reference value for new objects, but it can update existing objects and keeping reference to the value.|
|CountUsage|Int|Is an auto-calculated attribute that counts [Tilsyn] records that contain the [ID_Tilsynsresultat].|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: ReadBekaempelsesfirmaPaabudstyper
This method returns the complete list of [BekaempelsesfirmaPaabudstype] records from the database.

**Business Rules**
* This method is called with no input. Calculated attributes (IsDelete and CountUsage) are also returned.

**Input Object**
|Properties|Type|Note|
|--|--|--|
|N/A|||

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier|
|Navn|String|Unique for the same type of data.|
|Index|Int|The order in which the object appears in a list. It must be unique for each object of the same type.|
|IsDelete|Bool|An auto-calculated attribute that specifies whether this object can be deleted|
|Aktiv|Bool|Whether the object is active. When not active it cannot be used as chosen reference value for new objects, but it can update existing objects and keeping reference to the value.|
|CountUsage|Int|Number of times the option has been used in Rotteanmeldelse|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: ReadZoner
This method returns the complete list of [Zone] records from the database.

**Business Rules**
* This method is called with no input. Calculated attributes (IsDelete and CountUsage) are also returned.

**Input Object**
|Properties|Type|Note|
|--|--|--|
|N/A|||

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier|
|Navn|String|Unique for the same type of data.|
|Index|Int|The order in which the object appears in a list. It must be unique for each object of the same type.|
|IsDelete|Bool|An auto-calculated attribute that specifies whether this object can be deleted|
|Aktiv|Bool|Whether the object is active. When not active it cannot be used as chosen reference value for new objects, but it can update existing objects and keeping reference to the value.|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: ReadAarsager
This method returns the complete list of [Aarsager] records from the database

**Business Rules**
* This method is called with no input. Calculated attributes (IsDelete and CountUsage) are also returned.

**Input Object**
|Properties|Type|Note|
|--|--|--|
|N/A|||

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier|
|Navn|String|Unique for the same type of data.|
|Index|Int|The order in which the object appears in a list. It must be unique for each object of the same type.|
|IsDelete|Bool|An auto-calculated attribute that specifies whether this object can be deleted|
|Aktiv|Bool|Whether the object is active. When not active it cannot be used as chosen reference value for new objects, but it can update existing objects and keeping reference to the value.|
|CountUsage|Int|Is an auto-calculated attribute that counts [RotteanmeldelseAar-sag] records that contain the [ID_Aarsag].|
|IsR2|Bool|When metadata is requested by an R2-bekæmper, he will get a more limited subset of metadata for some of the objects. Basically, for all metadata that has the IsR2 property, the objects where IsR2=False will not be returned.|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|- General error message|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: ReadDyr
This method returns the complete list of [Dyr] records from the database

**Business Rules**
* This method is called with no input. Calculated attributes (IsDelete and CountUsage) are also returned.

**Input Object**
|Properties|Type|Note|
|--|--|--|
|N/A|||

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier|
|Navn|String|Unique for the same type of data.|
|Index|Int|The order in which the object appears in a list. It must be unique for each object of the same type.|
|IsDelete|Bool|An auto-calculated attribute that specifies whether this object can be deleted|
|Aktiv|Bool|Whether the object is active. When not active it cannot be used as chosen reference value for new objects, but it can update existing objects and keeping reference to the value.|
|CountUsage|Int|Number of times the option has been used in Rotteanmeldelse|
|IsR2|Bool|When metadata is requested by an R2-bekæmper, he will get a more limited subset of metadata for some of the objects. Basically, for all metadata that has the IsR2 property, the objects where IsR2=False will not be returned.|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: ReadPaabudstyper
This method returns the complete list of [Paabudstype] records from the database

**Business Rules**
* This method returns the complete list of [Paabudstype] records from the database in order of Index. Both calculated attributes (IsDelete and CountUsage) are also returned. Both calculated attributes (IsDelete and CountUsage) are also returned. 

**Input Object**
|Properties|Type|Note|
|--|--|--|
|N/A|||

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier|
|Navn|String|Unique for the same type of data.|
|Index|Int|The order in which the object appears in a list. It must be unique for each object of the same type.|
|IsDelete|Bool|An auto-calculated attribute that specifies whether this object can be deleted|
|Aktiv|Bool|Whether the object is active. When not active it cannot be used as chosen reference value for new objects, but it can update existing objects and keeping reference to the value.|
|CountUsage|Int|Is an auto-calculated attribute that counts [Paabud] records that contain the [ID_Paabudstype].|
|IsR2|Bool|When metadata is requested by an R2-bekæmper, he will get a more limited subset of metadata for some of the objects. Basically, for all metadata that has the IsR2 property, the objects where IsR2=False will not be returned.|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: ReadIngenBekaempelseAarsager
This method returns the complete list of [IngenBekaempelseAarsag]  records from the database

**Business Rules**
* This method is called with no input. Calculated attributes (IsDelete and CountUsage) are also returned.

**Input Object**
|Properties|Type|Note|
|--|--|--|
|N/A|||

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier|
|Navn|String|Unique for the same type of data.|
|Index|Int|The order in which the object appears in a list. It must be unique for each object of the same type.|
|IsDelete|Bool|An auto-calculated attribute that specifies whether this object can be deleted|
|Aktiv|Bool|Whether the object is active. When not active it cannot be used as chosen reference value for new objects, but it can update existing objects and keeping reference to the value.|
|CountUsage|Int|Is an auto-calculated attribute that counts [Rotteanmeldelse] rec-ords that contain the [ID_IngenBekaempelseAarsag].|
|IsR2|Bool|When metadata is requested by an R2-bekæmper, he will get a more limited subset of metadata for some of the objects. Basically, for all metadata that has the IsR2 property, the objects where IsR2=False will not be returned.|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: ReadBekaempelsestyper
This method returns the complete list of [IngenBekaempelsestyper]  records from the database

**Business Rules**
* This method is called with no input. Calculated attributes (IsDelete and CountUsage) are also returned.

**Input Object**
|Properties|Type|Note|
|--|--|--|
|N/A|||

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier|
|Navn|String|Unique for the same type of data.|
|Index|Int|The order in which the object appears in a list. It must be unique for each object of the same type.|
|IsDelete|Bool|An auto-calculated attribute that specifies whether this object can be deleted|
|Aktiv|Bool|Whether the object is active. When not active it cannot be used as chosen reference value for new objects, but it can update existing objects and keeping reference to the value.|
|CountUsage|Int|Is an auto-calculated attribute that counts [BekaempelseTypeRotteanmeldelse] records that contain the [ID_Bekaempelsestype].|
|IsGift|Bool|True when the Bekaempelsestype involves poison|
|IsFaelde|Bool|True when the Bekaempelsestype involves traps|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: ReadEjendomstyper
This method returns the complete list of [Ejendomstype] records from the database.

**Business Rules**
* This method is called with no input. Calculated attribute (IsDelete) is  also returned.

**Input Object**
|Properties|Type|Note|
|--|--|--|
|N/A|||

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier|
|Navn|String|Unique for the same type of data.|
|Index|Int|The order in which the object appears in a list. It must be unique for each object of the same type.|
|IsDelete|Bool|An auto-calculated attribute that specifies whether this object can be deleted|
|Aktiv|Bool|Whether the object is active. When not active it cannot be used as chosen reference value for new objects, but it can update existing objects and keeping reference to the value.|
|Branchekode|Int|Distinct code for industry|
|Landbrug|Bool|True if the ejendomstype is agriculture|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: ReadGift
This method returns the complete list of [Gift] records from the database.

**Business Rules**
* This method is called with no input. Calculated attributes (IsDelete and CountUsage) are also returned.

**Input Object**
|Properties|Type|Note|
|--|--|--|
|N/A|||

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier|
|Navn|String|Unique for the same type of data.|
|Index|Int|The order in which the object appears in a list. It must be unique for each object of the same type.|
|IsDelete|Bool|An auto-calculated attribute that specifies whether this object can be deleted|
|Aktiv|Bool|Whether the object is active. When not active it cannot be used as chosen reference value for new objects, but it can update existing objects and keeping reference to the value.|
|CountUsage|Int|Is auto calculated attribute. It counts [GiftanvendelseRotteanmeldelse] and [GiftanvendelseBekaempelsesfirma] and [GiftAnvendelseKloak] records that contain the [ID_Gift]|
|Styrke|Int|Strength of poison:<br>- 0: Weak<br>- 1: Average<br>- 2: Strong|
|IsR2|Bool|If value is False, then the item cannot be selected by R2-bekæmpere. Generally, this applies to strong poisons, which R2-bekæmpere are not allowed to use.|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: ReadRotterObserveret
This method returns the complete list of [RotterObserveret] records from the database.

**Business Rules**
* This method is called with no input. Calculated attributes (IsDelete and CountUsage) are also returned.

**Input Object**
|Properties|Type|Note|
|--|--|--|
|N/A|||

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Navn|String|Unique for the same type of data.|
|Index|Int|The order in which the object appears in a list. It must be unique for each object of the same type.|
|IsDelete|Bool|An auto-calculated attribute that specifies whether this object can be deleted|
|Aktiv|Bool|Whether the object is active. When not active it cannot be used as chosen reference value for new objects, but it can update existing objects and keeping reference to the value.|
|CountUsage|Int|Is an auto-calculated attribute that counts [RotteanmeldelseRotterObserveret] records that contain the [ID_RotterObserveret].|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: ReadIngenRoegProeveAarsager
This method returns the complete list of [IngenRoegProeveAarsag] records from the database.

**Business Rules**
* This method is called with no input. Calculated attributes (IsDelete and CountUsage) are also returned.

**Input Object**
|Properties|Type|Note|
|--|--|--|
|N/A|||

**Output Object**
|Properties|Type|Note|
|--|--|--|
|Id|Guid|Unique identifier|
|Navn|String|Unique for the same type of data.|
|Index|Int|The order in which the object appears in a list. It must be unique for each object of the same type.|
|IsDelete|Bool|An auto-calculated attribute that specifies whether this object can be deleted|
|Aktiv|Bool|Whether the object is active. When not active it cannot be used as chosen reference value for new objects, but it can update existing objects and keeping reference to the value.|
|CountUsage|Int|Number of times the option has been used in Rotteanmeldelse|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

# Method: ReadAarsagTyper
This method returns the complete list of [AarsagType] records from the database.

**Business Rules**
* This method is called with no input. Calculated attributes (IsDelete and CountUsage) are also returned.

**Input Object**
|Properties|Type|Note|
|--|--|--|
|N/A|||

**Output Object**
|Properties|Type|Note|
|--|--|--|
|ID|Guid|Unique identifier|
|Navn|String|Name of option|
|Success|String|Indicates if the service is success or failed.|
|ReasonCode|Int|The number to identify the error. 0 means success.|
|ReasonMessage|String|Descriptive text to explain the code.|
|ErrorMessage|String|General error message.|
|Errors|String|All errors occurred on server. One service call could fail for multiple errors.|

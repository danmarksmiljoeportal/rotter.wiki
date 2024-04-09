Various rules have been added over the years to ensure that Rat Occurrence data is dependable and uniform. This page lists the validations that you may encounter when committing Rat Occurrence records.

## CREATE/UPDATE: Avoiding Address Duplicate Rat Occurrence records
You cannot create more than one Rat Occurrence on the same address at the same time when it was performed by the same R1 Extermination Company or R2 Exterminator at the same coordinate on the Property. Same address is in the system interpreted as the same streetName, houseNumber and zipCode. So generally, two apartments in the same building is interpreted as the same address. If you are indeed handling two separate Rat Occurrences on the same address, which fx can happen on large properties like airports and industrial sites, you will need to register separate coordinates for the separate instances.

## CREATE/UPDATE: Avoiding Date Duplicate Rat Occurrence records
You cannot create a Rat Occurrence record on the same address and coordinate performed by the same R1 Extermination Company or R2 Exterminator within 28 days of another. In this scenario, you are expected to reopen the earlier Rat Occurrence and continue the extermination efforts in the context of that record.

## CREATE/UPDATE: Continuos Update of Rat Occurrence records
When you initially commit a Rat Occurrence via the REST service, you will in the response be given an ID. You must save this ID in your own system so that when you wish to update the Rat Occurrence, you can do this using this identifier. 

Municipalities are required to send **completed** Rotteanmeldelse only. This means that the Service Provider will receive an error if any data is missing. But, we allow Bekæmpelsesfirmaer and R2-bekæmpere to register Rotteanmeldelse without a Completion Date as to make it possible to use the web service for storing ongoing work. We do although allow Municipalities to edit Rotteanmeldelse belonging to bekæmpelsesfirmaer and R2-bekæmpere within their Municipality even if these do not have an “Afslutningsdato” yet.

## CREATE/UPDATE: Avoiding Close Date Proximity records on the Same Address
You cannot create a Rotteanmeldelse within 28 days of another Rotteanmeldelse on the same address, when it was performed by the same Bekæmpelsesfirma or R2 Bekæmper at the same position on the Ejendom. Logic being, that you need to reopen and continue the earlier one instead of making a new one.

## CREATE/UPDATE: Restrictions on setting Address or Extermination Company Owner on Rat Occurrences
Municipalities can add and update Rotteanmeldelse within their own borders. Bekæmpelsesfirma and R2-bekæmpere can only create/update Rotteanmeldelse that belong to themselves. Specifically:

If a municipality user is creating a rat occurrence:
- If the property of the new rat occurrence after create will be from a different municipality than the municipality user, then an error is thrown.

If a municipality user is updating a rat occurrence:
- If the property of an existing rat occurrence before update was from a different municipality than the municipality user, then an error is thrown.
- If the property of an existing rat occurrence after update will be from a different municipality than the municipality user, then an error is thrown.

If an extermination company user (both R1 and R2) is creating a rat occurrence:
- If the extermination company registered on the new rat occurrence after create will be from a different extermination company than the extermination company user, then an error is thrown.

If an extermination company user (both R1 and R2) is updating a rat occurrence:
- If the extermination company registered on the rat occurrence before update was from a different extermination company than the extermination company user, then an error is thrown.
- If the extermination company registered on the rat occurrence after update will be from a different extermination company than the extermination company user, then an error is thrown.

## CREATE/UPDATE: Editing Used and Returned Poison Registrations
Users can specify not only the amount of poison that was used (brought out) to combat the Rat occurrence, but also how much of this poison was brought back again after completion.

When logged in user is from an Extermination Company OR is an R2 Exterminator, then we will have then User cannot change already submitted Poison Usage or Return records. To correct you must add additional records that adjust the total value. 

Technical explanation:
- {poisonUseds} and {poisonReturneds} objects that were saved for a Rat Occurrence earlier, must still exist in the updated Rat Occurrence. I.e. you are not allowed to edit or delete {poisonUseds} and {poisonReturneds} objects when updating. If you want to change total net values used, you will need to add adjustments using additional {poisonUseds} and {poisonReturneds} objects.
- the way the code tests this is to compared the existing {poisonUseds} and {poisonReturneds} objects on the database with the {poisonUseds} and {poisonReturneds} objects on the Update Rat Occurrence request. If the former records do not all exist in the latter objects, then an error message will be returned. 

## CREATE/UPDATE: Date Required for Returned Poison
With the newest version of the system, the Returned Poison record will require values specified for all attributes of the returnedPoisons objects including date (which was not required for earlier versions):
- The date, amount, poison and poisonType attributes will all be required.

## CREATE/UPDATE: Final Calculation of Returned Poison Required
In order to ensure, that a final tally is carried out of poison used as compared to poison returned on a Rat Occurrence record, poison returned records will be required for all poison / poison type combinations, which until the completion date has a net usage of above 0 kilogram. This rule will be applied to the methods for create and update Rat Occurrence records. The rule specifies that:

WHEN
- A Rat Occurrence's completedDate is NOT NULL and notifiedDate (anmeldelsesdato) is equal to or larger than July 1, 2024.
THEN
- The rule requires that there must exist poisonReturneds objects for any combination of poison and poisonType used (poisonUseds) on the Rat Occurrence.
WHERE:
- the poisonUseds.Date = completedDate AND
- the net poison used* on the Rat Occurrence for the poison and poisonType is more than 0 kilogram (* net poison used is calculated as all the used poison/poisonType minus all the returned poison/poisonType on the Rat Occurrence) AND
- the amount registered must be equal to or above 0 kilogram* (*I.e. if there is no final change for returned poison, you must still register a poisonReturneds record for the poison/poisonType where amount=0)

ELSE
- You will not be allowed to register the Rat Occurrence record and get error message "You have to make a final registration of returned poison on the date of completion for any combination of poison/poisontype that you have used on the Rat Occurrence even if that value is 0. You are missing final returned poison registrations for the following poison/poisontypes: {poison_1/poisontype_1}, {poison_2/poisontype_2}, ..., {poison_n/poisontype_n}."

## CREATE/UPDATE: Follow-up date
- Each follow-up date value must be unique.
- Only one follow-up date value can be set in the future.
- All follow-up date values must be after the reported date.
- All follow-up date values must be before the completed date.

## CREATE/UPDATE: Enumeration Limitations
Find parameter enumerations at https://github.com/danmarksmiljoeportal/rotter/wiki/Parameter-Enumerations

Users will get an error if they try to use enumerations not listed on the above wiki page.
- DK error message: "Enumerationen {enumerationNumber} er ikke en lovlig værdien for {enumerationListName}"
- EN error message: "The enumeration {enumerationNumber} is not a legal value for {enumerationListName}"

R2-extermination companies cannot choose the following enumerations when updating Rat Occurrences:
- Poison with key value: 5, 6, 7
- Animal with key value: 2, 3, 4, 5, 6, 7, 8
- All values of NoExterminationReason

## CREATE/UPDATE: Validate exterminationPerformedBy Attribute
- When user is from Municipality, then he must choose a value from the following list: [`Kommunal bekæmpelse - eget personale`, `Kommunal bekæmpelse - bekæmpelsesfirma`, `Privat bekæmpelse (R1-autorisation)`, `Privat bekæmpelse (R2-autorisation)`]
- When user is from Extermination Company, then any value supplied for exterminationPerformedBy Attribute will be ignored and the value will automatically be set to the context type of Extermination Company using the method. I.e. it will automatically be set to either `Privat bekæmpelse (R1-autorisation)` when logged in user is from R1 Extermination Company or `Privat bekæmpelse (R2-autorisation)` when user is R2 Exterminator.
- When value = `Kommunal bekæmpelse - eget personale`:
    - CompletedDate must be have a value.
    - ExterminationCompany must be null.
-  When value <> `Kommunal bekæmpelse - eget personale`:
    - ExterminationCompany must have value and exist in database.
    - When value = `Privat bekæmpelse (R1-autorisation)` or value = `Kommunal bekæmpelse - bekæmpelsesfirma`: ExterminationCompany must be R1
    - When value = `Privat bekæmpelse (R2-autorisation)` : ExterminationCompany must be R2

## CREATE: General Required Data
- Property object requires the following data:
  - HouseNumber: Must have value
  - ZIPCode: Must have value and greater than 0
  - StreetCode & StreetName: At least one of them must have a value.
  - PropertyType2: It must have a value and be within a specified list: [`Tilsynspligtig ejendom`, `Beboelsesejendom`, `Fødevarevirksomhed`, `Anden industri`, `Kommunal institution m.v.`, `Privat-, statslig- eller regional institution m.v.`, `Andet`]
- notifiedDate is required
- Exterminator or AuthorizationNumber:  At least one of them must have a value.

## CREATE/UPDATE: Completion Rules for Municipality Users Only
When municipalities update any rat occurrence where animal='Rat' AND completedDate<>null then we want to know if any enforcement (håndhævelse) was carried out on it. Therefore the following validations are done:
- isEnforcementPerformed must have a value of TRUE or FALSE else error message is thrown.
  - if isEnforcementPerformed=TRUE THEN InjunctionTypes is required ELSE error message is thrown.
  - if isEnforcementPerformed=TRUE THEN EnforcementType is required ELSE error message is thrown.

## CREATE/UPDATE: Completion Rules for All User Types
When user sets a Rat Occurrence as complete, we will do some final checks that all required data has been added. A Rat Occurrence is seen as set completed when completedDate is NOT NULL. In this situation we will validate the following rules.
- When completedDate<>null AND THEN
  - animals property must have a value
  - ELSE throw error message: DK: 'Du skal vælge det dyr der forårsagede anmeldelsen' EN: 'You must select the animal that caused the occurrence'
- When animal='Rat' AND completedDate<>null AND exterminationPerformedBy<>`Privat bekæmpelse (R2-autorisation)` THEN
  - isExterminationPerformed property must have a value
  - ELSE throw error message: DK: 'Du skal indikere om du har udført bekæmpelse i forbindelse med anmeldelsen' EN: 'You must indicate whether you have carried out extermination efforts in connection with the rat occurrence'
- When animal='Rat' AND completedDate<>null AND exterminationPerformedBy=`Privat bekæmpelse (R2-autorisation)` THEN
  - isExterminationPerformed is automatically set to TRUE
- When animal='Rat' AND completedDate<>null THEN
  - ratObserveds property must have a value
  - ELSE throw error message: DK: 'Du skal specificere mindst en måde hvorpå rotter blev observeret' EN: 'You have to specify at least one way in which rats were observed'
- When animal='Rat' AND completedDate<>null THEN
  - isIndoor property must have a value
  - ELSE throw error message: DK: 'Du skal specificere om rotter blev set indendørs eller udendørs' EN: 'You must specify whether rats were seen indoors or outdoors'
- When animal='Rat' AND completedDate<>null THEN
  - reasons must have a value
  - ELSE throw error message: DK: 'Du skal specificere mindst en årsag til at der har været rotteforekomst' EN: 'You must specify at least one reason for the occurrence of rats'
- When animal='Rat' AND completedDate<>null AND exterminationPerformedBy<>`Privat bekæmpelse (R2-autorisation)` THEN
  - isExterminationPerformed must have a value
  - ELSE throw error message: DK: 'Du skal sætte ja eller nej til om bekæmpelse er foretaget' EN: 'You have to answer yes or no to whether extermination was carried out'
- When animal='Rat' AND completedDate<>null AND isExterminationPerformed=FALSE AND exterminationPerformedBy<>`Privat bekæmpelse (R2-autorisation)` THEN
  - noExterminationReason must have a value
  - ELSE throw error message: DK: 'Du skal specificere en årsag til at der ikke blev udført bekæmpelse' EN: 'You have to specify a reason for why extermination efforts were not performed'
- When animal='Rat' AND completedDate<>null AND exterminationPerformedBy=`Privat bekæmpelse (R2-autorisation)` THEN
  - isExterminationPerformed is automatically set to TRUE
- When animal='Rat' AND completedDate<>null AND isExterminationPerformed=TRUE THEN
  - exterminationMethods must have at least one item selected
  - ELSE throw error message: DK: 'Du skal specificere mindst en bekæmpelsestype der er benyttet på anmeldelsen' EN: 'You must specify at least one extermination method used on the rat occurrence'
  - If the value of ExterminationMethods is 3 (Udlægning af gift), at least one poisonUseds must be specified.
  - ELSE throw error message: DK: 'Du skal specificere mindst en gift som blev udlagt når du har brugt gift som bekæmpelsesmetode' EN: 'You have to specify at least one used poison when having used poison as extermination method'
- When animal='Rat' AND completedDate<>null AND exterminationPerformedBy<>`Privat bekæmpelse (R2-autorisation)` THEN
  - isSmokeTestPerformed must have a value
  - ELSE throw error message: DK: 'Du skal specificere hvorvidt der er udført røgprøve på anmeldelsen' EN: 'You must specify whether a smoke test was carried out on the rat occurrence'
- When animal='Rat' AND completedDate<>null AND exterminationPerformedBy=`Privat bekæmpelse (R2-autorisation)` THEN
  - isSmokeTestPerformed is automatically set to FALSE
  - noSmokeTestReason is automatically set to '9' ("Andet"/"Other")
- When animal='Rat' AND completedDate<>null AND isSmokeTestPerformed=FALSE AND exterminationPerformedBy<>`Privat bekæmpelse (R2-autorisation)` THEN
  - noSmokeTestReason must have a value
  - ELSE throw error message: DK: 'Du skal tilføje en årsag til at der ikke blev udført røgprøve på anmeldelsen' EN: 'You must specify a reason why no smoke test was carried out on the rat occurrence'
- When animal='Rat' AND completedDate<>null AND exterminationPerformedBy<>`Privat bekæmpelse (R2-autorisation)` THEN
  - isResidentsInformed must have a value
  - ELSE throw error message: DK: 'Du skal sætte en værdi for hvorvidt ejer, lejer eller dennes repræsentant blev informeret om giftudlægning' EN: 'You have to specify whether owner, tenant or their representative were informed about poison usage'
- When animal='Rat' AND completedDate<>null AND exterminationPerformedBy=`Privat bekæmpelse (R2-autorisation)` THEN
  - isResidentsInformed is automatically set to TRUE

## Handover Rat Occurrence
A Rat occurrence, which needs to be accepted or was already handed over, cannot be updated.

## Yearly submission
You cannot commit Rat Occurrences with dates inside years where the contact Municipality has already closed (officially submitted) the year in question.

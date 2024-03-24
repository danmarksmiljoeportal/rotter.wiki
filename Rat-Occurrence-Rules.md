Various rules have been added over the years to ensure that Rat Occurrence data is dependable and uniform. This page lists the added validations that you may encounter when committing Rat Occurrence records.

### Avoiding Address Duplicate Rat Occurrence records
You cannot create more than one Rat Occurrence on the same address at the same time when it was performed by the same R1 Extermination Company or R2 Exterminator at the same coordinate on the Property. Same address is in the system interpreted as the same streetName, houseNumber and zipCode. So generally, two apartments in the same building is interpreted as the same address. If you are indeed handling two separate Rat Occurrences on the same address, which fx can happen on large properties like airports and industrial sites, you will need to register separate coordinates for the separate instances.

### Avoiding Date Duplicate Rat Occurrence records
You cannot create a Rat Occurrence record on the same address and coordinate performed by the same R1 Extermination Company or R2 Exterminator within 28 days of another. In this scenario, you are expected to reopen the earlier Rat Occurrence and continue the extermination efforts in the context of that record.

### Continuos Update of Rat Occurrence records
When you initially commit a Rat Occurrence via the REST service, you will in the response be given an ID. You must save this ID in your own system so that when you wish to update the Rat Occurrence, you can do this using this identifier. 

Municipalities are required to send completed Rotteanmeldelse. This means that the Service Provider will receive an error if any data is missing. But, we allow Bekæmpelsesfirmaer and R2-bekæmpere to register Rotteanmeldelse without a Completion Date as to make it possible to use the web service for storing ongoing work. We do although allow Municipalities to edit Rotteanmeldelse belonging to ekæmpelsesfirmaer and R2-bekæmpere within their Municipality even if these do not have an “Afslutningsdato” yet.

### Avoiding Close Date Proximity records on the same address
You cannot create a Rotteanmeldelse within 28 days of another Rotteanmeldelse on the same address, when it was performed by the same Bekæmpelsesfirma or R2 Bekæmper at the same position on the Ejendom. Logic being, that you need to reopen and continue the earlier one instead of making a new one.

### Restrictions on setting Address or Extermination Company Owner on Rat Occurrences
Municipalities can add and update Rotteanmeldelse within their own borders. Bekæmpelsesfirma and R2-bekæmpere can only create/update Rotteanmeldelse that belong to themselves.

### Specifying returned poison
Users can specify not only the amount of poison that was used (brought out) to combat the Rat occurrence, but also how much of this poison was brought back again after completion.

### Editing Used and Returned Poison registrations
When logged in user is from an Extermination Company OR is an R2 Exterminator, then we will have then User cannot change already submitted Poison Usage or Return records. To correct you must add additional records that adjust the total value.
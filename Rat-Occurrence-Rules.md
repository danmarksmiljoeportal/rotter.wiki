Various rules have been added over the years to ensure that Rat Occurrence data is dependable and uniform. This page lists the added validations that you may encounter when committing Rat Occurrence records.

### Avoiding Address Duplicate Rat Occurrence records
You cannot create more than one Rat Occurrence on the same address at the same time when it was performed by the same R1 Extermination Company or R2 Exterminator at the same coordinate on the Property. Same address is in the system interpreted as the same streetName, houseNumber and zipCode. So generally, two apartments in the same building is interpreted as the same address. If you are indeed handling two separate Rat Occurrences on the same address, which fx can happen on large properties like airports and industrial sites, you will need to register separate coordinates for the separate instances.

### Avoiding Date Duplicate Rat Occurrence records
You cannot create a Rat Occurrence record on the same address and coordinate performed by the same R1 Extermination Company or R2 Exterminator within 28 days of another. In this scenario, you are expected to reopen the earlier Rat Occurrence and continue the extermination efforts in the context of that record.

### Continuos Update of Rat Occurrence records
When you initially commit a Rat Occurrence via the REST service, you will in the response be given an ID. You must save this ID in your own system so that when you wish to update the Rat Occurrence, you can do this using this identifier. 

### xxx
Municipalities are required to send completed Rotteanmeldelse. This means that the Service Provider will receive an error if any data is missing. But, we allow Bekæmpelsesfirmaer and R2-bekæmpere to register Rotteanmeldelse without a “Afslutningsdato” as to make it possible to use the web service for storing ongoing work. We do although allow Municipalities to edit Rotteanmeldelse belonging to ekæmpelsesfirmaer and R2-bekæmpere within their Municipality even if these do not have an “Afslutningsdato” yet.
You cannot create more than one Rotteanmeldelse on the same address at the same time, when it was performed by the same Bekæmpelsesfirma or R2 Bekæmper at the same position on the Ejendom. Same address is in the system interpreted as “adgangsadresse”, i.e. “Vejnavn”, “Husnr” and “Postnummer”. So generally, two apartments in the same building is interpreted as the same address.
You cannot create a Rotteanmeldelse within 28 days of another Rotteanmeldelse on the same address, when it was performed by the same Bekæmpelsesfirma or R2 Bekæmper at the same position on the Ejendom. Logic being, that you need to reopen and continue the earlier one instead of making a new one.
Municipalities can add and update Rotteanmeldelse within their own borders.
Bekæmpelsesfirma and R2-bekæmpere can only create/update Rotteanmeldelse that belong to them.
From Version 20.3 the users can specify not only the amount of poison that was used (brought out) to combat the rat occurrence, but also how much of this poison was brought back again after completion. From v21.1 this returned poison information will be required for each type of poison used.
From Version 22.2, when logged in user is from a bekæmpelsesfirma OR is an R2-bekæmper then we will have the following extended rule:
1) If user is updating a Rotteanmeldelse and all the array of {Giftanvendelse} objects does not contain at least all of the exact same [RotteanmeldelseGiftAnvendelse] objects as already exist on the database for it, we will throw error: "Du må ikke ændre på allerede indleverede giftanvendelsesobjekter. Hvis du har lavet en fejl må du registrere nye objekter og sidenhen tage de fejlagtige objekter retur når du lukker anmeldelsen."
2) In other words, you cannot allow change of already posted {Giftanvendelse} objects; you can only “edit” these by adding additional {Giftanvendelse} objects OR undo them when completing the rotteanmeldelse by adding appropriate GiftReturned objects.
# Afsluttede rotteanmeldelser
A chart showing xxx

**Database**
- Results come from table: [report].[AnmeldelseMaaned]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/xxx **TBD**

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to xxx **TBD**
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**TBD**

***
# Andel af kommuner med kloakrottebekæmpelse i hovedledningerne
A chart showing xxx

**Database**
- Results come from table: [report].[KloakBekaempelse]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/xxx **TBD**

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to xxx **TBD**
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**TBD**

***
# Bekæmpelsesmetoder
A chart showing the development of different Extermination Methods given to Rat Occurrences over yearly periods. 

**Database**
- Results come from table: [report].[RotteanmeldelsesBekaempelsestype] and [report].[RotteanmeldelsesBekaempelsestype_HeleLandet]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/rotteanmeldelsesbekaempelsestype/{kommune}/{yearfrom}/{yearto}/{byabsolute}

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to 2015
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**Andet (f.eks. skydevåben, hund m.m.) per municipality(m)/year(y)**
COUNT RA WHERE [RA].[RotteanmeldelseBekaempelsestype] IN "Andet (f.eks. skydevåben, hund m.m.)" AND was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND municality=(m) AND year=(y) AND RA is not deleted (IsDeleted=0).

Technical Note

- Percentage is as percentage of the total instances of [RA].[RotteanmeldelseBekaempelsestype] of RA, i.e. the total percentage across the series per year is 100, but would have been less if denominator was RA, as some RA use more than one [RotteanmeldelseBekaempelsestype].

**Andet (f.eks. skydevåben, hund m.m.) per year(y) for hele landet**
COUNT RA WHERE [RA].[RotteanmeldelseBekaempelsestype] IN "Andet (f.eks. skydevåben, hund m.m.)" AND was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND year=(y) AND RA is not deleted (IsDeleted=0).

Technical Note

- Percentage is as percentage of the total instances of [RA].[RotteanmeldelseBekaempelsestype] of RA, i.e. the total percentage across the series per year is 100, but would have been less if denominator was RA, as some RA use more than one [RotteanmeldelseBekaempelsestype].

**Elektriske fælder per municipality(m)/year(y)**
COUNT RA WHERE [RA].[RotteanmeldelseBekaempelsestype] IN "Elektriske fælder" AND was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND municality=(m) AND year=(y) AND RA is not deleted (IsDeleted=0).

Technical Note

- Percentage is as percentage of the total instances of [RA].[RotteanmeldelseBekaempelsestype] of RA, i.e. the total percentage across the series per year is 100, but would have been less if denominator was RA, as some RA use more than one [RotteanmeldelseBekaempelsestype].

**Elektriske fælder per year(y) for hele landet**
COUNT RA WHERE [RA].[RotteanmeldelseBekaempelsestype] IN "Elektriske fælder" AND was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND year=(y) AND RA is not deleted (IsDeleted=0).

Technical Note

- Percentage is as percentage of the total instances of [RA].[RotteanmeldelseBekaempelsestype] of RA, i.e. the total percentage across the series per year is 100, but would have been less if denominator was RA, as some RA use more than one [RotteanmeldelseBekaempelsestype].

**Levende fangende fælder  per municipality(m)/year(y)**
COUNT RA WHERE [RA].[RotteanmeldelseBekaempelsestype] IN "Levende fangende fælder" AND was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND municality=(m) AND year=(y) AND RA is not deleted (IsDeleted=0).

Technical Note

- Percentage is as percentage of the total instances of [RA].[RotteanmeldelseBekaempelsestype] of RA, i.e. the total percentage across the series per year is 100, but would have been less if denominator was RA, as some RA use more than one [RotteanmeldelseBekaempelsestype].

**Levende fangende fælder per year(y) for hele landet**
COUNT RA WHERE [RA].[RotteanmeldelseBekaempelsestype] IN "Levende fangende fælder" AND was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND year=(y) AND RA is not deleted (IsDeleted=0).

Technical Note

- Percentage is as percentage of the total instances of [RA].[RotteanmeldelseBekaempelsestype] of RA, i.e. the total percentage across the series per year is 100, but would have been less if denominator was RA, as some RA use more than one [RotteanmeldelseBekaempelsestype].

**Smækfælder  per municipality(m)/year(y)**
COUNT RA WHERE [RA].[RotteanmeldelseBekaempelsestype] IN "Smækfælder" AND was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND municality=(m) AND year=(y) AND RA is not deleted (IsDeleted=0).

Technical Note

- Percentage is as percentage of the total instances of [RA].[RotteanmeldelseBekaempelsestype] of RA, i.e. the total percentage across the series per year is 100, but would have been less if denominator was RA, as some RA use more than one [RotteanmeldelseBekaempelsestype].

**Smækfælder per year(y) for hele landet**
COUNT RA WHERE [RA].[RotteanmeldelseBekaempelsestype] IN "Smækfælder" AND was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND year=(y) AND RA is not deleted (IsDeleted=0).

Technical Note

- Percentage is as percentage of the total instances of [RA].[RotteanmeldelseBekaempelsestype] of RA, i.e. the total percentage across the series per year is 100, but would have been less if denominator was RA, as some RA use more than one [RotteanmeldelseBekaempelsestype].

**Udlægning af gift (antikoagulanter) per municipality(m)/year(y)**
COUNT RA WHERE [RA].[RotteanmeldelseBekaempelsestype] IN "Udlægning af gift (antikoagulanter)" AND was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND municality=(m) AND year=(y) AND RA is not deleted (IsDeleted=0).

Technical Note

- Percentage is as percentage of the total instances of [RA].[RotteanmeldelseBekaempelsestype] of RA, i.e. the total percentage across the series per year is 100, but would have been less if denominator was RA, as some RA use more than one [RotteanmeldelseBekaempelsestype].

**Udlægning af gift (antikoagulanter) per year(y) for hele landet**
COUNT RA WHERE [RA].[RotteanmeldelseBekaempelsestype] IN "Udlægning af gift (antikoagulanter)" AND was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND year=(y) AND RA is not deleted (IsDeleted=0).

Technical Note

- Percentage is as percentage of the total instances of [RA].[RotteanmeldelseBekaempelsestype] of RA, i.e. the total percentage across the series per year is 100, but would have been less if denominator was RA, as some RA use more than one [RotteanmeldelseBekaempelsestype].

***

# Gebyr for den kommunale rottebekæmpelse
A chart showing xxx

**Database**
- Results come from table: [dbo].[Indberetning]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/xxx **TBD**

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to xxx **TBD**
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**TBD**

***

# Hvem varetager bekæmpelsen
A chart showing xxx

**Database**
- Results come from table: [report].[HvemVaretagerBekaempelsen]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/xxx **TBD**

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to xxx **TBD**
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**TBD**

***

# Håndhævelser (sikring, renhold, undersøgelse)
A chart showing xxx

**Database**
- Results come from table: [report].[PaabudGivet]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/xxx **TBD**

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to xxx **TBD**
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**TBD**

***

# Indikatorer for den Kommunale Rottebekæmpelse
A chart showing the performance of municipality managed Rotteanmeldelse activities.

**Database**
- Results come from table: [report].[Effektiv] and [report].[Effektiv_HeleLandet]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: HTML
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/effektiv/{kommune}/{yearfrom}/{yearto}

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross the entire country
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to 2015
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**Anmeldelsesdato til første besøg INDE (dage gns) per municipality(m)/year(y)**
AVERAGE number of days across RA it took between the date that a Rotteanmeldelse (RA) was reported (Anmeldelsesdato) until the first date that a visit was done (earliest related Opfoelgningsdatoer) WHERE the visit was indoors (IsIndendoers=TRUE) AND had at least one visit (count (Opfoelgningsdatoer>=1) AND was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND municality=(m) AND year=(y) AND RA is not deleted (IsDeleted=0).

**Anmeldelsesdato til første besøg INDE (dage gns) per year(y) for the whole country**
AVERAGE number of days across RA it took between the date that a Rotteanmeldelse (RA) was reported (Anmeldelsesdato) until the first date that a visit was done (earliest related Opfoelgningsdatoer) WHERE the visit was indoors (IsIndendoers=TRUE) AND had at least one visit (count (Opfoelgningsdatoer>=1) AND was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND year=(y) AND RA is not deleted (IsDeleted=0).

**Anmeldelsesdato til første besøg UDE (dage gns) per municipality(m)/year(y)**
AVERAGE number of days across RA it took between the date that a Rotteanmeldelse (RA) was reported (Anmeldelsesdato) until the first date that a visit was done (earliest related Opfoelgningsdatoer) WHERE the visit was indoors (IsIndendoers=FALSE) AND there was at least one visit (count of Opfoelgningsdatoer>=1) AND was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND municality=(m) AND year=(y) AND RA is not deleted (IsDeleted=0).

**Anmeldelsesdato til første besøg UDE (dage gns) per year(y) for the whole country**
AVERAGE number of days across RA it took between the date that a Rotteanmeldelse (RA) was reported (Anmeldelsesdato) until the first date that a visit was done (earliest related Opfoelgningsdatoer) WHERE the visit was indoors (IsIndendoers=FALSE) AND there was at least one visit (count of Opfoelgningsdatoer>=1) AND was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND year=(y) AND RA is not deleted (IsDeleted=0).

**Gennemsnitlige besøg per anmeldelse per municipality(m)/year(y)**
AVERAGE number of visits (count of related Opfoelgningsdatoer) of each RA WHERE one or more visit (=where COUNT of related Opfoelgningsdatoer>0) AND RA was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND municality=(m) AND year=(y) AND RA is not deleted (IsDeleted=0).

Technical Note
- We exclude records with 0 visits (=where COUNT of related Opfoelgningsdatoer=0) from both numerator and denominator, as we will assume these are unclean records.

**Gennemsnitlige besøg per anmeldelse per year(y) for the whole country**
AVERAGE number of visits (count of related Opfoelgningsdatoer) of each RA WHERE one or more visit (=where COUNT of related Opfoelgningsdatoer>0) AND RA was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND year=(y) AND RA is not deleted (IsDeleted=0).

Technical Note
- We exclude records with 0 visits (=where COUNT of related Opfoelgningsdatoer=0) from both numerator and denominator, as we will assume these are unclean records.

**Antal steder med kun ét besøg (pct) - Gift per municipality(m)/year(y)**
Result is NUMERATOR / DENOMINATOR AS PCT (*100)
NUMERATOR: Count total number of RA WHERE just one visit (=where COUNT of related Opfoelgningsdatoer=1) AND RA.Bekæmpelsestyper IN ("Udlægning af gift") and RA was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND municality=(m) AND year=(y) AND RA is not deleted (IsDeleted=0).
DENOMINATOR: Count total number of RA WHERE one or more visit (=where COUNT of related Opfoelgningsdatoer>0) AND RA.Bekæmpelsestyper IN ("Udlægning af gift") AND RA was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND municality=(m) AND year=(y) AND RA is not deleted (IsDeleted=0).

Technical Note
- We exclude records with 0 visits (=where COUNT of related Opfoelgningsdatoer=0) from both numerator and denominator, as we will assume these are unclean records.

**Antal steder med kun ét besøg (pct) - Gift per year(y) for the whole country**
Result is NUMERATOR / DENOMINATOR AS PCT (*100)
NUMERATOR: Count total number of RA WHERE just one visit (=where COUNT of related Opfoelgningsdatoer=1) AND RA.Bekæmpelsestyper IN ("Udlægning af gift") and RA was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND year=(y) AND RA is not deleted (IsDeleted=0).
DENOMINATOR: Count total number of RA WHERE one or more visit (=where COUNT of related Opfoelgningsdatoer>0) AND RA.Bekæmpelsestyper IN ("Udlægning af gift") AND RA was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND year=(y) AND RA is not deleted (IsDeleted=0).

Technical Note
- We exclude records with 0 visits (=where COUNT of related Opfoelgningsdatoer=0) from both numerator and denominator, as we will assume these are unclean records.

**Antal steder med kun ét besøg (pct) - Fælder per municipality(m)/year(y)**
Result is d NUMERATOR / DENOMINATOR AS PCT (*100)
NUMERATOR: COUNT total number of RA WHERE RA has just one visit (COUNT of related Opfoelgningsdatoer=1) AND RA.Bekæmpelsestyper IN {"Smækfælder" OR "Levende fangende fælder" OR "Elektriske fælder"} _(i.e. just one or more of these to be included)_ AND RA was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND municality=(m) AND year=(y) AND RA is not deleted (IsDeleted=0).
DENOMINATOR: COUNT total number of RA WHERE one or more visit (=where COUNT of related Opfoelgningsdatoer>0) AND RA.Bekæmpelsestyper IN {"Smækfælder" OR "Levende fangende fælder" OR "Elektriske fælder"} _(i.e. just one or more of these to be included)_ AND RA was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND municality=(m) AND year=(y) AND RA is not deleted (IsDeleted=0).

Technical Note
- We exclude records with 0 visits (=where COUNT of related Opfoelgningsdatoer=0) from both numerator and denominator, as we will assume these are unclean records.

**Antal steder med kun ét besøg (pct) - Fælder per year(y) for the whole country**
Result is d NUMERATOR / DENOMINATOR AS PCT (*100)
NUMERATOR: COUNT total number of RA WHERE RA has just one visit (COUNT of related Opfoelgningsdatoer=1) AND RA.Bekæmpelsestyper IN {"Smækfælder" OR "Levende fangende fælder" OR "Elektriske fælder"} _(i.e. just one or more of these to be included)_ AND RA was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND year=(y) AND RA is not deleted (IsDeleted=0).
DENOMINATOR: COUNT total number of RA WHERE one or more visit (=where COUNT of related Opfoelgningsdatoer>0) AND RA.Bekæmpelsestyper IN {"Smækfælder" OR "Levende fangende fælder" OR "Elektriske fælder"} _(i.e. just one or more of these to be included)_ AND RA was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND year=(y) AND RA is not deleted (IsDeleted=0).

Technical Note
- We exclude records with 0 visits (=where COUNT of related Opfoelgningsdatoer=0) from both numerator and denominator, as we will assume these are unclean records.

**Orientering of giftudlægning (pct) per municipality(m)/year(y)**
Result is NUMERATOR / DENOMINATOR AS PCT (*100)
NUMERATOR: COUNT RA WHERE "Ejer, lejer eller dennes repræsentant informeret om giftudlægning"([BeboereInformeret])=TRUE AND RA.Bekæmpelsestyper IN "Udlægning af gift" AND RA was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND municality=(m) AND year=(y) AND RA is not deleted (IsDeleted=0).
DENOMINATOR: COUNT RA WHERE RA.Bekæmpelsestyper IN "Udlægning af gift" RA was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND municality=(m) AND year=(y) AND the RA is not deleted (IsDeleted=0).

**Orientering om giftudlægning (pct) per year(y) for the whole country**
Result is NUMERATOR / DENOMINATOR AS PCT (*100)
NUMERATOR: COUNT RA WHERE "Ejer, lejer eller dennes repræsentant informeret om giftudlægning"([BeboereInformeret])=TRUE AND RA.Bekæmpelsestyper IN "Udlægning af gift" AND RA was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND year=(y) AND RA is not deleted (IsDeleted=0).
DENOMINATOR: COUNT RA WHERE RA.Bekæmpelsestyper IN "Udlægning af gift" RA was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND year=(y) AND the RA is not deleted (IsDeleted=0).

***

# Kommunal rottebekæmpelse udlicitering eller eget personale
A chart showing xxx

**Database**
- Results come from table: [report].[Bekaempelsesudfoerende]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/xxx **TBD**

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to xxx **TBD**
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**TBD**

***

# Kommunale handlingsplaner
A table showing some of the latest information about municipalities' action plans ("handlingsplaner").

**Database**
- Results come from table: [dbo].[Indberetning]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Table
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/?

**Data Logic**
All data for this report is extracted from [dbo].[Indberetning]
We get data per municipality (m) for each row.
- "Kommune" = (m)
- "Link til handlingsplan" = get all [dbo].[Indberetning] related to (m) where [HandlingsplanLink] is NOT NULL. Select among these the one belonging to [Indberetning} which has highest value for [Aar]. Show value from [HandlingsplanLink].
"Begrænsning på den private bekæmpelse" = get all  get all [dbo].[Indberetning] related to (m) where [RestriktionPrivatFirma] is NOT NULL. Select among these the one belonging to [Indberetning} which has highest value for [Aar].
- - Show value "Nej" if [RestriktionPrivatErhverv] = FALSE AND [RestriktionPrivatFirma] = FALSE
- - Show value "Ja" if [RestriktionPrivatErhverv] = TRUE OR [RestriktionPrivatFirma] = TRUE
- "Senest revideret" = get all [dbo].[Indberetning] related to (m) where [HandlingsplanRevisionsDato] is NOT NULL. Select among these the one belonging to [Indberetning} which has highest value for [Aar]. Show value from [HandlingsplanRevisionsDato].

***

# Kommunernes og forsyningernes kloakrottebekæmpelse
A chart showing xxx

**Database**
- Results come from table: [report].[KloakMidler]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/xxx **TBD**

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to xxx **TBD**
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**TBD**

***

# Orienteringspligt status
A chart showing xxx

**Database**
- Results come from table: [dbo].[Indberetning]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/xxx **TBD**

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to xxx **TBD**
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**TBD**

***

# Rotteanmeldelser (indendørs udendørs)
A chart showing xxx

**Database**
- Results come from table: [report].[AnmeldelseAar]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/xxx **TBD**

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to xxx **TBD**
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**TBD**

***

# Rotteanmeldelser (rotter andre dyr)
A chart showing xxx

**Database**
- Results come from table: [report].[AnmeldelseAar]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/xxx **TBD**

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to xxx **TBD**
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**TBD**

***

# Rotteanmeldelser fordelt på ejendomstyper
A chart showing xxx

**Database**
- Results come from table: [RotteanmeldelserPerEjendomstype]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/xxx **TBD**

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to xxx **TBD**
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**TBD**

***

# Rotteanmeldelser inkl. rotter registreret ved kampagnebesøg i landzone landbrugsejendomme i byzone
A chart showing xxx

**Database**
- Results come from table: [report].[AnmeldelseAar]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/xxx **TBD**

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to xxx **TBD**
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**TBD**

***

# Rottespærrer på kommunale institutioner
A chart showing xxx

**Database**
- Results come from table: [Report].[Rottespaerer]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/xxx **TBD**

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to xxx **TBD**
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**TBD**

***

# Rottespærrer på private, statslige og regionale institutioner m.v.
A chart showing xxx

**Database**
- Results come from table: [report].[RottespaererPrivate]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/xxx **TBD**

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to xxx **TBD**
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**TBD**

***

# Samlede årlige opgørelser af kommunale udgifter
A chart showing xxx

**Database**
- Results come from table: [report].[KommuneOmkostninger]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/xxx **TBD**

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to xxx **TBD**
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**TBD**

***

# Udgifter til rottebekæmpelsen
A chart showing xxx

**Database**
- Results come from table: [dbo].[Indberetning]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/xxx **TBD**

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to xxx **TBD**
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**TBD**

***

# Udviklingen i brug af gift (brutto) ift indsats
A chart showing xxx

**Database**
- Results come from table: [report].[GiftForbrugPerStyrke]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/xxx **TBD**

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to xxx **TBD**
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**TBD**

***

# Udviklingen i brug af gift (netto) ift indsats
A chart showing xxx

**Database**
- Results come from table:  [report].[GiftForbrugPerStyrke]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/xxx **TBD**

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to xxx **TBD**
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**TBD**

***

# Årsag til ingen røgprøve
A chart showing xxx

**Database**
- Results come from table: [Report].[IngenRoegProeveAarsag]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/xxx **TBD**

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to xxx **TBD**
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**TBD**

***

# Årsager til rotteanmeldelse
A chart showing xxx

**Database**
- Results come from table: [report].[RotteanmeldelsePerAarsagType]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/xxx **TBD**

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to xxx **TBD**
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**TBD**

***

# Årsager til rotteanmeldelse detaljeret
A chart showing xxx

**Database**
- Results come from table: [report].[RotteanmeldelsePerAarsag]

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Image
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/xxx **TBD**

**Recalculate Logic**
- No results were manually imported
- Locked results (meaning they are locked for change): 2015, 2016, 2017
- Results calculated recurringly: 2018, 2019, 2020, 2021

## Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to xxx **TBD**
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

## Results

**TBD**
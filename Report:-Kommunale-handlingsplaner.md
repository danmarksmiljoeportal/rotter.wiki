# General information
A table showing....

**Database**
- Results come from table: [x

**Access**
- Report example is found at: https://public-rottereden.miljoeportal.dk/Public
- REST service response format: Table
- REST service endpoint: https://public-rest-rottereden.miljoeportal.dk/report/v1/
- REST service request format: jsonpasync/rotteanmeldelsesbekaempelsestype/{kommune}/{yearfrom}/{yearto}/{byabsolute}

**Recalculate Logic**
- ...

# Filters

**Kommune (municipality)**
- "Hele landet" calculates values accross all municipalities
- 98 municipalities in dropdown

**År (year)**
- "Fra år" hardcoded to 2015
- "Til år" always current year
- The year an RA belongs to depends on its anmeldelsesdato i.e. which year it is within: 1/1-{year} to 31/12-{year}

# Results

**Andet (f.eks. skydevåben, hund m.m.) per municipality(m)/year(y)**
COUNT RA WHERE [RA].[RotteanmeldelseBekaempelsestype] IN "Andet (f.eks. skydevåben, hund m.m.)" AND was managed by municipalities ([Bekaempelsesudfoerende] in ('Kommunal bekæmpelse - eget personale','Kommunal bekæmpelse - bekæmpelsesfirma',NULL)) AND municality=(m) AND year=(y) AND RA is not deleted (IsDeleted=0).

Technical Note


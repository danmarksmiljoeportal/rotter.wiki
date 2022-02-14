# General information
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


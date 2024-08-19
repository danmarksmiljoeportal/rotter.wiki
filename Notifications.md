**Notification type: Kommune informeres om ny anmeldelse**<br>
MessageType=0<br>
Trigger: Når en privat rottebekæmper eller bekæmpelsesfirma opretter en ny rotteanmeldelse.<br>
Trigger algorithm:<br>
Message: Bekæmper fra {firma} (CVR: {firma Cvr}) har oprettet en ny rotteanmeldelse.<br>
Sendes til: Kommunen<br>

**Notification type: Kommune informeres om afsluttet anmeldelse**<br>
MessageType=1<br>
Trigger: Når en privat rottebekæmper afslutter en rotteanmeldelse.<br>
Trigger algorithm: <br>
Message: Bekæmper fra {firma} (CVR: {firma Cvr}) har afsluttet en rotteanmeldelse.<br>
Sendes til: Kommunen<br>

**Notification type: Bekæmpelsesfirma informeres om anmeldelse der ikke er afsluttet indenfor 35 dage**<br>
MessageType=2<br>
Trigger: Når en rotteanmeldelse tilhørende privat rottebekæmper eller bekæmpelsesfirma endnu ikke er færdiggjort indenfor 35 dage.<br>
Trigger algorithm:<br>
Message: Påmindelse om at rotteanmeldelsen på adressen {adresse} skal afsluttes hurtigst muligt og der er nu allerede gået 35 dage siden anmeldelse<br>
Sendes til: Privat rottebekæmper eller bekæmpelsesfirma (påmindelse)<br>

**Notification type: Kommune informeres om anmeldelse der ikke er afsluttet indenfor 35 dage**<br>
MessageType=3<br>
Trigger: Når en rotteanmeldelse tilhørende privat rottebekæmper eller bekæmpelsesfirma endnu ikke er færdiggjort indenfor 35 dage.<br>
Trigger algorithm:<br>
Message: Bekæmper fra {firma} (CVR: {firma Cvr}) har ikke afsluttet rotteanmeldelse indenfor 35 dage.<br>
Sendes til: Kommunen<br>

**Notification type: Bekæmpelsesfirma informeres om anmeldelse der ikke er afsluttet indenfor 50 dage**<br>
MessageType=4<br>
Trigger: Når en rotteanmeldelse tilhørende privat rottebekæmper eller bekæmpelsesfirma endnu ikke er færdiggjort indenfor 50 dage.<br>
Trigger algorithm:<br>
Message: Påmindelse om at rotteanmeldelsen på adressen {adresse} skal afsluttes hurtigst muligt og der er nu allerede gået 50 dage siden anmeldelse<br>
Sendes til: Privat rottebekæmper eller bekæmpelsesfirma (påmindelse)<br>

**Notification type: Kommune informeres om anmeldelse der ikke er afsluttet indenfor 50 dage**<br>
MessageType=5<br>
Trigger: Når en rotteanmeldelse tilhørende privat rottebekæmper eller bekæmpelsesfirma endnu ikke er færdiggjort indenfor 50 dage.<br>
Trigger algorithm:<br>
Message: Bekæmper fra {firma} (CVR: {firma Cvr}) har ikke afsluttet rotteanmeldelse indenfor 50 dage<br>
Sendes til: Kommunen<br>

**Notifikationstype: Anmeldelse blev startet med en gift hvis styrke hverken er "svag" eller "andet"**<br>
MessageType=6<br>
Trigger: When a Rat Observation of an R1 or R2 Rat Extermination Company was not started with a Poison where Poison Strength was "weak" or "other".<br>
Trigger algorithm:<br>
> Rotteanmeldelse is created/updated WHERE
> 1) It is created by a Bekæmpelsesfirma/privat bekæmper (BF) AND
> 2) At least one related RotteanmeldelseGiftAnvendelse object AND
> 3) All the RotteanmeldelseGiftAnvendelse object related with lowest Date have Styrke NOT IN (0,3) (_i.e "Andet" or "Svag_) AND
> 4) A messageType=6 notification does not exist already for the Rotteanmeldelse

Message: Bekæmper fra {firma} (CVR: {firma Cvr}) ikke startet med en svag gift<br>
Sendes til: Kommunen<br>

**Notification type: Bekæmper har skiftet fra en type gift til en anden på samme anmeldelse**<br>
MessageType=7<br>
Trigger: Når der skiftes til brug af en ny type gift på den samme rotteanmeldelse tilhørende privat rottebekæmper eller bekæmpelsesfirma.<br>
Trigger algorithm:<br>
Message: Bekæmper fra {firma} (CVR: {firma Cvr}) har skiftet gifttype<br>
Sendes til: Kommunen<br>

**Notification type: Bekæmpelsesfirma har brugt mere eller mindre gift end anbefalet**<br>
MessageType=8<br>
Trigger: Når der benyttes mere eller mindre gift end de grænseværdier der er sat i rottehullet på en rotteanmeldelse tilhørende privat rottebekæmper eller bekæmpelsesfirma. Lige nu er øvre grænse for alle gifte sat til 100 kg. Der er ikke sat nogen nedre grænse, hvorfor alle værdier ned til 0 godkendes. Negative værdier tillades ikke.<br>
Trigger algorithm:<br>
Message: Bekæmper fra {firma} (CVR: {firma Cvr}) har brugt mere eller mindre gift end anbefalet<br>
Sendes til: Kommunen<br>

**Notification type: Privat bekæmper har bedt om at kommunen overtager bekæmpelsen ift en anmeldelse**<br>
MessageType=9<br>
Trigger: Når en privat rottebekæmper vil overdrage en rotteanmeldelse til kommunen.<br>
Trigger algorithm:<br>
Message: Bekæmper fra {childRatOccurrence ExterminationCompany Name} (CVR: {childRatOccurrence ExterminationCompany Cvr}) har bedt kommunen overtage bekæmpelsen<br>
Sendes til: Kommunen<br>

**Notification type: Privat bekæmper har bedt om at et bekæmpelsesfirma overtager bekæmpelsen ift en anmeldelse**<br>
MessageType=10<br>
Trigger: Når en privat rottebekæmper vil overdrage en rotteanmeldelse til et bekæmpelsesfirma.<br>
Trigger algorithm:<br>
Message: Bekæmper fra {childRatOccurrence ExterminationCompany Name} (CVR: {childRatOccurrence ExterminationCompany Cvr}) har R1-autoriseret om at overtage bekæmpelsen<br>
Sendes til: Bekæmpelsesfirma<br>

**Notification type: Bekæmper har oprettet en anmeldelse hvis årsag er interessant for kommunen**<br>
MessageType=11<br>
Trigger: Når en rotteanmeldelse tilhørende privat rottebekæmper eller bekæmpelsesfirma får sat en årsag til rotteanmeldelse som i administrationssiderne i rottehullet er markeret med et hak i “notifikation”. Det vil sige en årsag som menes interessant for kommunen. Senest er de årsagstyper der er markeret som interessante, alle dem som er afløbsrelaterede.<br>
Trigger algorithm:<br>
Message: Bekæmper fra {firma} har noteret at årsagen til anmeldelsen er: {årsag}<br>
Sendes til: Kommunen<br>

**Notification type: Notifikation om, at det er tid til at følge op på en anmeldelse**<br>
MessageType=12<br>
Trigger: Det er muligt for privat rottebekæmper og bekæmpelsesfirma at blive notificeret af systemet før en opfølgningsdato. Bruger kan selv sætte antal dages varsel. Når denne varselsperiode indtræffer, så sendes notifikation.<br>
Trigger algorithm:<br>
Message: Husk du skal lave opfølgende bekæmpelse på rotteanmeldelse den {opfølgningsdato} på adressen {adresse}<br>
Sendes til: Privat rottebekæmper og bekæmpelsesfirma<br>

**Notification type: Sendes til kommunen hvis den ikke har indleveret nye eller redigeret eksisterende anmeldelser i rottehullet i 14 dage eller mere**<br>
MessageType=13<br>
Trigger: Hvis kommunen ikke har oprettet/redigeret nogen rotteanmeldelse i 14 dage, så sendes en advarsel om at systemet muligvis er nede.<br>
Trigger algorithm: Trigger is run nightly and checks for each Municipality(x) IF<br>
> Any Rotteanmeldelse(y) belonging to Municipality(x) exists where [AendretAfBrugerId] belongs to Municipality(x) AND
> Rotteanmeldelse(y)'s [AendretDato]< now - 14 days

Message: Vær opmærksom på, at det er {antal dage} dage siden jeres kommune senest har indleveret eller opdateret en rotteanmeldelse i rottehullet. Denne notifikation indeholder et link til den seneste rotteanmeldelse der blev modtaget af Rottedatabasen fra jeres myndighed.<br>
Sendes til: Kommunen<br>

**Notification type: Når bekæmper har mærket en adresse som fødevarevirksomhed, men adressen ikke er fundet på smileyordningen**<br>
MessageType=14<br>
Trigger: Når en bekæmper opretter en rotteanmeldelse hvor adressen ikke er på smileyordningen, men bekæmper har vurderet ejendomme som fødevarevirksomhed.<br>
Message: Der er på adressen {adresse} ikke registreret en fødevarevirksomhed omfattet af smileyordning, men bekæmperen vurderer, at det er en fødevarevirksomhed. Kommunen skal underrette fødevarestyrelsen herom.<br>
Sendes til: Kommunen<br>

**Notification type: Når bekæmper har oprettet en anmeldelse på en adresse som også eksisterer på smileyordningen**<br>
MessageType=15<br>
Trigger: Når en bekæmper opretter en rotteanmeldelse hvor adressen ikke er på smileyordningen<br>
Message: Der er registreret en anmeldelse på adressen {adresse} hvor der også er registreret en virksomhed omfattet af smileyordningen. Du kan undersøge nærmere på www.findsmiley.dk.<br>
Sendes til: Kommunen<br>
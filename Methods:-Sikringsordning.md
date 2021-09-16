The following page describes the different methods offered for read, edit, update and delete of Sikringsordning

# Method: UpdateSikringsordning
The UpdateSikringsordning method will be used to both create and edit Sikringsordning objects. This method is used for Municipality only. For the equivalent method for Bekæmpelsesfirma, please see method: UpdateMySikringsordning.

**Business Rules**
* This method is called with SikringsordningUpdate object.
* If the identifier of the Sikringsordning business object is set to ”0”, then it means that the method will create a new Sikringsordning. If the value is different from ”0”, then the method will look to update an existing object. Whenever the method is used, the response will include the SikringsordningID as well as ServiceResult. It is expected that applications using the web service will save the SikringsordningID to-gether with the object so as to later be able to update the object – as well as to ensure that the object was properly updated via the service.
* There is a special treatment for unknown {Sikringsordning}.{BekaempelsesfirmaCVR}. If the CVR is legal (8 digit number and does not exist in [Bekaempelsesfirma] table, then:

> a. Create new [Bekaempelsesfirma] record; Set:
> > i. [Bekaempelsesfirma].[Navn] = ”Ukendt {0}” where {0} is now() datetime<br>
> > ii. [CVR]= {BekaempelsesfirmaCVR}<br>
> > iii. [IsBekaempelsesfirma]=True<br>
> > iv. [IsGiftLeverandoer]=False<br>
> > v. [Active]=False<br>

> b. Send email to all useres where [Bruger].[AdminInfoModtager]=True<br>
> > i. Subject ”Ukendt CVR tilføjet Rottedatabasen”<br>
> > ii. Text ”Følgende ukendte CVR er tilføjet til Rottedatabasen: {0}” where {0} is the CVR of the new [Bekaempelsesfirma] record<br>

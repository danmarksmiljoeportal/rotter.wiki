The following release notes only apply to change for the REST Service that are relevant for systems that interact with the methods of this service.

## 25.2 Release Notes

Collect more Info when Animal is Mouse
- More attributes are now required when your Occurence is done for Animal=Mouse.
- Given that we now accept more attributes for Mouse, we also have new validations. These can be found [here](https://github.com/danmarksmiljoeportal/rotter/wiki/Rat-Occurrence-Rules-25.2). Look for changes in **bold**.
- When setting Animal=Mouse, the service also offers you to supply values for the many of the attributes that also are offered for Animal=Rat:
- - ratObserveds
- - - Change label to "Rotter/mus observeret"
- - isIndoor
- - - Change label to "Valg mellem om rotter/mus blev observeret indendørs eller udendørs."
- - reasons
- - - Change label to "Årsag til rotte- eller musforekomst"
- - poisonUseds / poisonReturneds objects
- - - The exact same rules as for Animal=Rat apply.
- - - No label changes needed
- - exterminationMethods
- - - No label changes needed
- - followUpDates
- - - No label changes needed
- - isResidentsInformed
- - - No label changes needed
- - isExterminationPerformed
- - - No label change
- Some attributes will not be required for Animal=Mouse and will thus still differ from Animal=Rat. These are:
- - isSmokeTestPerformed
- - noSmokeTestReason
- - noExterminationReason
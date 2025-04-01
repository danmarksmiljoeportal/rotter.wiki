The following release notes only apply to change for the REST Service that are relevant for systems that interact with the methods of this service.

## 25.2 Release Notes

Collect more Info when Animal is Mouse
- More attributes are now required when your Occurence is done for Animal=Mouse.
- Given that we now accept more attributes for Mouse, we also have new validations. These can be found [here](https://github.com/danmarksmiljoeportal/rotter/wiki/Rat-Occurrence-Rules-25.2). Look for changes in **bold**.
- When setting Animal=Mouse, the service also offers you to supply values for the many of the attributes that also are offered for Animal=Rat:
- - ratObserveds
- - - Change label to inform that this field now applies to both Rat and Mouse
- - isIndoor
- - - Change label to inform that this field now applies to both Rat and Mouse
- - reasons
- - - Change label to inform that this field now applies to both Rat and Mouse
- - poisonUseds / poisonReturneds objects
- - - The exact same rules as for Animal=Rat apply.
- - - Change label to inform that this field now applies to both Rat and Mouse
- - exterminationMethods
- - - Change label to inform that this field now applies to both Rat and Mouse
- - followUpDates
- - - Change label to inform that this field now applies to both Rat and Mouse
- - isResidentsInformed
- - - Change label to inform that this field now applies to both Rat and Mouse
- - isExterminationPerformed
- - - Change label to inform that this field now applies to both Rat and Mouse
- Some attributes will not be required for Animal=Mouse and will thus still differ from Animal=Rat. These are:
- - isSmokeTestPerformed
- - noSmokeTestReason
- - noExterminationReason
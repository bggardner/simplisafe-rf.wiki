# Protocol Details
* [RF Protocol](/bggardner/simplisafe-rf/wiki/RF%20Protocol)
* [Application Protocol](/bggardner/simplisafe-rf/wiki/Application%20Protocol)
* [RF Hardware](/bggardner/simplisafe-rf/wiki/RF%20Hardware)

# Python Class Tree
* Message - Base class for all messages
    * BaseStationKeypadMessage - Message sent from a Base Station to a Keypad
        * AbstractBaseStationKeypadAddComponentSerialMenuResponse
            * BaseStationKeypadAddCoDetectorMenuResponse
            * BaseStationKeypadAddEntrySensorMenuResponse
            * BaseStationKeypadAddFreezeSensorMenuResponse
            * BaseStationKeypadAddGlassbreakSensorMenuResponse
            * BaseStationKeypadAddKeychainRemoteMenuResponse
            * BaseStationKeypadAddMotionSensorMenuResponse
            * BaseStationKeypadAddPanicButtonMenuResponse
            * BaseStationKeypadAddSmokeDetectorMenuResponse
            * BaseStationKeypadAddWaterSensorMenuResponse
        * AbstractBaseStationKeypadSimpleStatusMessage
            * BaseStationKeypadOffResponse
            * BaseStationKeypadTestModeOffResponse
            * BaseStationKeypadTestModeOnResponse
        * AbstractBaseStationKeypadSimpleMenuMessage
            * BaseStationKeypadAddComponentMenuResponse
            * BaseStationKeypadChangePinConfirmMenuResponse
            * BaseStationKeypadChangePinMenuResponse
            * BaseStationKeypadChangePrefixMenuResponse
            * BaseStationKeypadClearSensorError1Update
            * BaseStationKeypadClearSensorError2Update
            * BaseStationKeypadClearSensorError3Update
            * BaseStationKeypadClearSensorError4Update
            * BaseStationKeypadExitMenuResponse
        * AbstractBaseStationKeypadRemoveComponentScrollMenuResponse
            * BaseStationKeypadRemoveCoDetectorScrollMenuResponse
            * BaseStationKeypadRemoveEntrySensorScrollMenuResponse
            * BaseStationKeypadRemoveFreezeSensorScrollMenuResponse
            * BaseStationKeypadRemoveGlassbreakSensorScrollMenuResponse
            * BaseStationKeypadRemoveKeychainRemoteScrollMenuResponse
            * BaseStationKeypadRemoveMotionSensorScrollMenuResponse
            * BaseStationKeypadRemovePanicButtonScrollMenuResponse
            * BaseStationKeypadRemoveSmokeDetectorScrollMenuResponse
            * BaseStationKeypadRemoveWaterSensorScrollMenuResponse
        * BaseStationKeypadAwayResponse
        * BaseStationKeypadDisarmPinResponse
            * BaseStationKeypadInvalidDisarmPinResponse
            * BaseStationkeypadValidDisarmPinResponse
        * BaseStationKeypadEnterMenuResponse
        * BaseStationKeypadEntrySensorUpdate
        * BaseStationKeypadExtendedStatusMessage
            * BaseStationKeypadExtendedStatusRemoteUpdate
            * BaseStationKeypadExtendedStatusResponse
            * BaseStationKeypadExtendedStatusUpdate
        * BaseStationKeypadHomeResponse
        * BaseStationKeypadPanicUpdate
        * BaseStationKeypadMenuPinResponse
            * BaseStationKeypadInvalidMenuPinResponse
            * BaseStationKeypadValidMenuPinResponse
        * BaseStationKeypadNewPrefixResponse
        * BaseStationKeypadOffRemoteUpdate
        * BaseStationKeypadRemoveComponentConfirmMenuResponse
        * BaseStationKeypadRemoveComponentSelectMenuResponse
        * BaseStationKeypadSensorErrorUpdate
        * BaseStationKeypadStatusUpdate
    * ComponentMessage - Message not sent by a Base Station
        * KeypadMessage - Message sent by a Keypad
            * KeypadRemoveComponentScrollMenuRequest
            * KeypadPinMessage
                * KeypadDisarmPinRequest
                * KeypadMenuPinRequest
                * KeypadNewPinRequest
            * AbstractKeypadSimpleRequest
                * KeypadAddComponentLastTypeMenuRequest
                * KeypadAddComponentMenuRequest
                * KeypadAwayRequest
                * KeypadChangePinConfirmMenuRequest
                * KeypadChangePinMenuRequest
                * KeypadEnterMenuRequest
                * KeypadExitMenuRequest
                * KeypadExtendedStatusRequest
                * KeypadHomeRequest
                * KeypadOffRequest
                * KeypadPanicRequest
                * KeypadRemoveComponentMenuRequest
                * KeypadRemoveComponentSelectMenuRequest
                * KeypadTestModeOnRequest
                * KeypadTestModeOffRequest
            * KeypadPrefixRequest
            * AbstractKeypadModifyComponentRequest
                * KeypadAddCoDectectorMenuRequest
                * KeypadAddEntrySensorMenuRequest
                * KeypadAddFreezeSensorMenuRequest
                * KeypadAddGlassbreakSensorMenuRequest
                * KeypadAddKeychainRemoteMenuRequest
                * KeypadAddMotionSensorMenuRequest
                * KeypadAddPanicButtonMenuRequest
                * KeypadAddSmokeDetectorMenuRequest
                * KeypadAddWaterSensorMenuRequest
                * KeypadRemoveComponentConfirmMenuRequest
            * KeypadAddComponentTypeMenuRequest
        * SensorMessage - Message sent by a sensor
            * _CoDetectorMessage*_
            * EntrySensorMessage
            * _FreezeSensorMessage*_
            * _GlassbreakSensorMessage_
            * KeychainRemoteMessage
            * MotionSensorMessage
            * _PanicButtonMessage_
            * _SmokeDetectorMessage_
            * _WaterSensorMessage*_
            * _* not implemented yet_
* UniqueEnum - Python Enum with unique values
    * Message.OriginType
    * KeypadMessage.EventType
    * KeypadAddComponentTypeMenuRequest.ComponentType
    * BaseStationKeypadMessage.MessageType
    * BaseStationKeypadMessage.InfoType
    * BaseStationKeypadStatusMessageTrait.ErrorFlags
    * BaseStationKeypadExtendedStatusMessage.ArmedStatusType
    * BaseStationKeypadExtendedStatusMessage.EntrySensorStatusType
    * BaseStationKeypadDisarmPinResponse.ResponseType
    * BaseStationKeypadMenuPinResponse.ResponseType
    * AbstractBaseStationKeypadAddComponentSerialMenuResponse.ResponseType
    * BaseStationKeypadEntrySensorUpdate.UpdateType
    * SensorMessage.EventType

## Trait Classes
Trait classes are only used with multiple inheritance as the non-primary parent/superclass.  They provide common attributes and non-initilization methods for the classes that inherit them.
* BaseStationKeypadMenuMessageTrait - Message regarding Keypad menu events
* BaseStationKeypadResponseTrait - Response to Keypad requests
* BaseStationKeypadSimpleMessageTrait - No payload body
* BaseStationKeypadStatusMessageTrait - Message regarding status (non-menu) events
* BaseStationKeypadUpdateTrait - Unrequested message
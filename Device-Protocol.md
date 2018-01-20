# BaseStation
* Initial power-on
    1. BaseStationKeypadPowerOnUpdate
    1. BaseStationKeypadTestModeOnUpdate
    1. BaseStationClearSensorError1Update*
    1. BaseStationClearSensorError2Update*
    1. BaseStationClearSensorError3Update*
    1. BaseStationClearSensorError4Update*
    
    _\* May be replaced by BaseStationSensorErrorUpdate_
* Power outage
    1. BaseStationKeypadStatusUpdate (ErrorFlags.POWER_OUTAGE = 1)
* Power restored
    1. BaseStationKeypadStatusUpdate (ErrorFlags.POWER_OUTAGE = 0)
* Test mode timeout (after 20 minutes)
    1. BaseStationKeypadTestModeOffUpdate


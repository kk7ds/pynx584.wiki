**NOTE: These HomeAssistant details may be out-of-date; consult https://home-assistant.io for the latest**

Once you have the nx584_server set up, you may wish to configure Home Assistant. There are three parts to this:
1. NX584 Alarm Control Panel - This is used to display the current status of the panel (armed/disarmed) as well as arming and disarming the panel.
For information on how to enable this in Home Assistant, go here: https://home-assistant.io/components/alarm_control_panel.nx584/
TL;DR: Add this to your configuration.yaml:
```
alarm_control_panel:
  - platform: nx584
    host: 192.168.1.100
    port: 5007
```
2. Binary Sensor Status - This is used to present the status of each zone, sensor to Home Assistant for the purposes of automating certain events such as turning a light on when motion is detected for example.
For information on how to enable this in Home Assistant, go here: https://home-assistant.io/components/binary_sensor.nx584/
TL;DR: Add this to your configuration.yaml (adapt to your specific needs):
```
binary_sensor:
  - platform: nx584
    host: 192.168.1.100
    port: 5007
    exclude_zones:
      - 9
      - 10
      - 11
      - 12
    zone_types:
      1: motion
      2: motion
      3: motion
      4: motion
      5: motion
      6: opening
      7: motion
      8: opening
```
3. Automating based on binary_sensor status - Adding an automation that uses the binary_sensors. This example turns on a light when motion is detected after sunset. You can add this as an automation.yaml entry for HASS.IO:
```
- id: ACTION-001
  alias: Action - Turn off lamp in bedroom after 10min of no movement detected
  trigger:
  - entity_id: binary_sensor.bedroom
    platform: state
    to: 'off'
    for:
      minutes: 10
  condition:
  - condition: sun
    after: sunset
  action:
  - alias: Turn off the Bedroom Lamp
    data:
      entity_id: light.bedroom_lamp
    service: light.turn_off
```
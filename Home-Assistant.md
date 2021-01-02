# USB-Power - Home Assistant Integration
Here is a short summary of how I integrated the USB-Power into my HASSIO-installation.

## Sensor
In the sensor/USB_Power.yaml file:

```
# PSU01
# ========
- platform: mqtt
  name: "PSU01 Voltage"
  unit_of_measurement: "V"
  state_topic: "PSU01/voltage"
- platform: mqtt
  name: "PSU01 Amp"
  unit_of_measurement: "mA"
  state_topic: "PSU01/amp
```

## input_number
In the configuration.yaml I have this:
```
input_number:
  set_psu01_display:
    name: PSU Display
    icon: mdi:history
    mode: box
    initial: 0
    min: 0
    max: 5
    step: 1
```
## Automation
In the file automation/USB_Power.yaml
```
- alias: Temp slider moved
  trigger:
    platform: state
    entity_id: input_number.set_psu01_display
  action:
    service: mqtt.publish
    data:
      topic: 'PSU01/cmd'
      retain: true
      payload: "{{ states('input_number.set_psu01_display') | int }}"
```
## ui-lovelace
In the ui-lovelace/usb.yaml I have:
```
cards:
  - type: history-graph
    title: "PSU-01: Last 12 hours"
    hours_to_show: 12
    entities:
      - entity: sensor.psu01_amp
      - entity: sensor.psu01_voltage

  - type: entities
    title: PSU01 Display Setting
    show_header_toggle: false
    entities:
      - entity: input_number.set_psu01_display
```
## The resulting page
![HASSIO](https://github.com/ralmaas/USB-Power/blob/main/Pictures/HASSIO.png)

## Something went wrong...
As shown in the "PSU01 Amp" graph I reloaded the Wemos D1 **WITH** a charging load attached. This caused the initial calibration of the "0 mA" detection to fail [the device under charging was drawing some 300mA which the code set as baseline for 0mA] and when the load was removed it started to show some -300mA drawn!!!

Lesson Learned: Check that NO load is attached to the Unit when new code is uploaded or the unit is connected to mains voltage.


I could make a small change in the code:

I know that the actual readout of the ADC at no current drawn in my build is around 140. If the calibration routine, calibrateAmp(), called from the setup function is finding a calibration value of say 200 or more it could halt the program with a display message of "Remove Load and Restart".
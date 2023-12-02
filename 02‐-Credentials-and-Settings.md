02- Credentials and Settings
## Credentials and Settings

There are two files included with the main .ino file and you will need to edit both of these files before installing the firmware on your D1 Mini or ESP32 board.  There are also a couple sections in the main .ino file, such as radio station presets, that you may wish to review and/or change.  All these are described below.

### Credentials.h

The credentials file contains your particular information for WiFi and MQTT.  Edit this file and supply your own information.

_All values, except for MQTTPORT should be enclosed in double-quote marks. Just replace the values between the quotes with your particular values._  All values are case-sensitive.  If the example shows quote marks, those quote marks should be included when substituting your values.

|Define | Example | Description |
|-------|---------|-------------|
| SID   | "YOUR_WIFI_SSID" |Enter your wifi SSID or name
| PW    | "YOUR_WIFI_PASSWORD"|Enter the password for your Wifi
| MQTTUSERNAME | "MQTT_USER" |Enter the user name for your MQTT broker
| MQTTPASSWORD | "MQTT_PASSWORD" |Enter the password for your MQTT broker
| MQTTSERVER | "192.168.1.108" |Enter the IP address or URL for your MQTT broker
| MQTTPORT | 1883 |Enter the port for the MQTT broker.  By default this is 1883 and should not be quoted
| AP_SSID | "fm_receiver" |Enter the SSID the ESP board will broadcast if it cannot connect to wifi
| AP_PWD | "hot_spot_pw" | Password for the AP hot spot

After making the appropriate changes, save the file.  You should not need to edit this file again unless any of the above information changes.

### Settings.h

This file contains additional options and settings. You should update them as needed to match your build and preferences.  You can change any of the MQTT setting to different names and/or topics if desired.  Just be sure to update any external applications sending or receiving these MQTT topics (such as Home Assistant) are updated to match. If quotes are shown in the examples below, your values should include those quotes as well.

***Important Note***:  As currently written, the code requires that the WIFIMODE be set to 1 or 2 and MQTTMODE must be enabled with a valid MQTT broker entered in the Credentials.h file.

| Define | Default | Description
|--------|---------|------------
| WIFIMODE| 2 | 0 = AP only, 1 = wifi only, 2 = both
| MQTTMODE| 1 | 0 = Disable MQTT, 1 = enable (WIFIMODE must be 1 or 2)
| MQTT_TOPIC_SUB|"cmnd/fmrecvr"| Default MQTT subcribe topic for receiving commands
| MQTT_TOPIC_PUB|"stat/fmrecvr"| Default MQTT topic used to publish clock states
| SERIAL_DEBUG|1| 0 = disabled (must disable if using RX/TX pins), 1 = enable

**OTA update settings** - Do not change these unless you have a need and understand what you are doing

| Variable | Default | Description
|----------|---------|------------
| ota_flag | true | Must be true for board to broadcast port to IDE upon boot
| ota_boot_time_window | 2500 | Minimum time on boot for IP address to broadcast port to IDE, in milliseconds
| ota_time_window | 20000 | Time to pause code for upload to start, in milliseconds.  Setting too high may result in watchdog reset

**Boot up options** - These options can be changed after the board boots via either the serial console (if serial is enabled in Settings.h) and/or MQTT, but the values below will be used whenever the board first boots.  You can change any of the values to match your start-up preferences.

| Variable| Default | Description
|---------|---------|------------
| bootPreset | 0 | The preset station to use at startup.  Note that the preset station array (see below) is zero-based, so the first station is 'preset 0' and the last station is 'preset n-1'
| bootVolume| 8 | Initial volume at boot. Valid values are 0 -15.
| bootMute | false | Boot with mute enabled (true) or disabled (false).
| bootSoftMute | true | Boot with soft mute enabled (true) or disabled (false).  Soft mute will mute any stations with a weak signal, static, etc.
| bootStereo| true | Boot in stereo mode (true) or mono (false).

 
### fm_receiver_mqtt.ino

There are two sections right near the top of the .ino file, after the initial #defines that you may wish to review.  They are clearly marked with comments.  Changing any of these are optional, but you will probably at least want to change the station presets to match stations in your area.

**Client and Host Names** - Changing these are optional, but each device on your network should have unique client and host names.  Note that there are separate sections here for ESP8266 and ESP32 that allow you to have both boards on your network.

| Define | Default | Description
|--------|---------|------------
| MQTTCLIENT| "fm_recevier" | MQTT client name (every MQTT client must have unique name)
| WIFIHOSTNAME| "FM_RECEIVER" | Wifi host name - should show up in router under this name
| OTA_HOSTNAME|"FM_RECEIVER_OTA"| Hostname to broadcast as port in the IDE for OTA Updates.

**FM Station Presets** - This section allows you to define FM stations to use as presets.  Presets are defined in the code as the MHz frequency x 100.... e.g. 89.30 would be entered as 8930.

Example/Default Values:
```
RADIO_FREQ preset[] = {
  9470,   // Sender: WFBQ Q95
  10450,  // Sender: WJJK Classic Hits
  9710,   // Sender: WLHK Hank FM
  9550,   // Sender: WFMS 95.5
  9950,   // Sender: WZPL 
  9310,   // Sender: WIBC Talk
  9830,   // Sender: WZRL
  10670   // Sender: WTLC
};
```

You can edit, add or remove from this list as meets your needs, separating each value with a comma.  Note that within the code, as would be expected with an Arduino array, the station list is zero-based so that the first station is preset 0 and the last station is total number of presets (n) - 1.  **HOWEVER** this is 'converted' for MQTT.  When receiving or sending a command for a preset via MQTT, the first station is preset 1 and the last station is preset n.  

Be sure to save the files after making any changes.  The application must be compiled and uploaded via USB or OTA update after any changes before they will take effect.


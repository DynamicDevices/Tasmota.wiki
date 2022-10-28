# Background

Dynamic Devices has been working in on a concept product called the [Kettle Companion](https://kettlecompanion.com) for the past couple of years. The Kettle Companion is an assisted living product, that helps those who live apart to stay connected, by illuminating when a loved one activates their kettle at home.

This is signaled through a monitoring plug and communicated via Wi-Fi to a paired Kettle Companion in another user’s home. Additionally, if there is a change in pattern of use, for instance, an elderly parent has not had their habitual morning cup of tea by the usual time, the paired Kettle Companion will illuminate red. A text message alert can also be sent to the owner of this appliance, prompting them to check on their loved one. 

For more details see our [explainer video](https://www.youtube.com/watch?v=oo9bA4kgZE8).

# Challenges

We use a modified OpenSource smart home automation software stack called [Tasmota](https://tasmota.github.io/docs/). We feel this is a rich, mature smart home framework supporting secure MQTT based communications and is best-in-class.

Tasmota requires use of an Espressif ESP8266 or ESP32 series microcontroller.

Historically we have been able to source rebranded white box Chinese manufactured smart plugs made by Tuya and rebranded 2NICE, Avatar and many other brands. Tuya has now moved away from using ESP parts in favour of Realtek parts which we do not support.

In addition Tuya are reluctant to allow the replacement of their own firmware, which sends data through their own Chinese servers, with firmware which is not under their control. In the past it was possible to use their bootloader to replace their firmware with Tasmota but this is no longer possible with their newer firmware.

We also have questions about the reliability and maintainability of these Chinese made plugs (e.g. internal fuse is not removable and CE certifications).

All of the above lead us to wish to manufacture our own smart power sensing plug in the UK.

# Cellular Support and Disruptive Innovations

Feedback from the marketplace is that it is complicated to connect a device to a WiFI network, and it is less than ideal particularly for older people. A much better solution is to have a cellular capable device which can simply be plugged into a power socket in a home, business or other location, and which will then immediately connect to the Internet.

- We are using a 5G capable cellular modem with global support for 5G NB-IoT and CAT-M1 LTE M1 with fallback to 2G. This means we can deploy in most areas.

- We are using an internal microchip eSIM. This can be remote provisioned which means that there doesn't need to be a hole in the enclosure to insert and remove SIMs, and we don't need to manage populations of physical SIMs across devices.

- we are working with a major global cellular IoT data platform to provide devices with a lifetime amount of pre-provisioned data which means that issues around contract management for data usage are minimised. This platform allows us to aggregate data usage across devices and to determine "triggers" when usage hits unexpected levels in order to deal with issues before they become a problem.

# A Gateway for secure IoT Sensor Telemetry

 
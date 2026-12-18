# Aura AQ Hub

A lot of you asked me to make an Aura without a screen. So naturally, here I am with a 10.1-inch touchscreen :)

I actually started with a little ESP32-S3 board for the screenless Aura Satellite. I took the display interface out of the Aura firmware and started moving the settings to a web page. Then I got stuck.

Okay, you’ve set it up. Now where do you see the readings? If you have Home Assistant, great. But what if you don’t?

Some of you sent me photos of three or four Auras in the same house. That’s one of the reasons I built **Aura AQ Hub**. I can see the air quality in every room from my desk. And since I’m already looking at the bedroom on the screen, I can turn off the light from here too.

![Aura AQ Hub on its desk stand with readings from six rooms on the 10.1-inch touchscreen.](assets/aura-aq-hub-prototype.jpg)

*My working prototype. The antennas fold down. If there’s no room left on your desk for a cup of coffee, you can hang the Hub on the wall. Photo edited with AI.*

**The Hub is in [prelaunch on MakerWorld](https://makerworld.com/en/crowdfunding/467-aura-aq-hub).** I’ve given this a lot of thought, and I’ve decided to open-source the firmware for both the Hub and Aura AQ 2.0 by release day. I’ll publish the Hub source code here. The 3D-printable enclosure files and assembly guides will be the paid part of the project on MakerWorld.

## Which room needs fresh air?

Take a look at the living room and the bedroom. They’re in the same house, but the living room is at **1,420 ppm CO₂** and the bedroom is at **560 ppm**. I’d start with the living room.

![The Overview screen shows CO₂, temperature, humidity and particle readings for six rooms. The living room is highlighted.](assets/aura-aq-hub-overview.png)

Tap a room to see its readings, charts and device controls. My prototype supports **up to eight zones and eight air quality measurement points**.

- **Already have an Aura?** I’m building Aura AQ 2.0 for the monitor you already own. On my prototype, the Hub finds the Aura over Bluetooth. I pick a room and the Hub passes along the Wi-Fi and MQTT settings.
- **Starting with the Hub?** Put a Sensirion SEN66 or SEN69C inside it. The Hub can then measure the air in that room, leaving seven measurement points for other rooms.

If there’s already an Aura next to the Hub, I’d save the money on that extra sensor.

With [Aura Link](https://link.aura-aq.com/demo) connected, the Hub also checks the weather and outdoor air quality before suggesting you open a window. If it’s pouring outside, it can tell you to wait.

## What happens if two things go wrong at once?

Say I’ve kicked up some dust in the workshop and the leak sensor in the kitchen goes off. I want to know about both, but I’m going to the kitchen first.

![The Events screen puts a leak under the kitchen sink at the top, above a high CO₂ reading and a low battery.](assets/aura-aq-hub-events.png)

**Events** shows what happened, where and when. It puts urgent alerts first and lets me know when a sensor stops reporting.

## Do I need Home Assistant?

**No.** I can pair supported lights, plugs and sensors directly with the Hub using an optional ESP32-C6-Zero-B as a Zigbee coordinator. On my bench, I pulled the power while the Hub was running. When I plugged it back in, the Hub brought its Zigbee network back up on its own.

I use device descriptions from the Zigbee2MQTT catalog. I can look up your plug in there, but I’d still like to plug it into the wall and see what it actually does with the Hub. I’ll share the list of models I’ve tested.

### What if my devices are already in Home Assistant?

Leave them paired where they are. I’m testing a **local Home Assistant integration** that lets you choose which devices to show on the Hub. It starts with your existing Home Assistant areas. You can move a device to another room on the Hub later.

![The living room on the Hub with light and plug controls from Home Assistant, the pendant light at 60% brightness and an open patio door.](assets/aura-aq-hub-home-assistant.png)

If Home Assistant restarts, the devices you added through it show up as unavailable until it comes back. The ones paired directly with the Hub keep working. You only need the Hub’s Zigbee coordinator if you pair Zigbee devices directly with it.

The Hub can also send Aura readings to Home Assistant over local MQTT. If an Aura already publishes directly to your broker, it can keep doing that with the Hub switched off. If the Aura loses its connection to the broker, the Hub can forward the readings as long as it can still reach both the Aura and the broker.

**Neither setup needs an Aura Link subscription.** If the internet goes down, you can still see readings and alerts over your home network, use local Home Assistant controls and operate devices paired directly with the Hub.

## What’s inside?

I’m using ready-made boards and plug-in cables. **No soldering required.**

![The Hub with its back cover off, showing the Waveshare board, Aura PCB, Zigbee coordinator and internal cables. Photo edited with AI.](assets/aura-aq-hub-inside.jpg)

**Please wait for the final parts list before ordering.** Here’s what I’m using or testing on the prototype.

| Part | Details |
| --- | --- |
| Board and display | Waveshare ESP32-P4-WIFI6-POE-ETH-E, SKU 36433, with the 10.1-inch touchscreen |
| Aura PCB | The photo shows v1.1. A spare v1.0 works too. |
| Power and storage | 5 V USB supply (I recommend 3 A) and a 16–32 GB FAT32 microSD card for history and updates |
| Wi-Fi | One external 2.4 GHz SMA male antenna and a 15 cm IPEX3 / MHF III to SMA female cable |
| Optional Zigbee coordinator | ESP32-C6-Zero-B, SKU 34981, without soldered headers, and a flat 30 cm USB-A to USB-C data cable with a T5 angled plug |
| External Zigbee antenna | A second 2.4 GHz SMA male antenna and a 5–10 cm IPEX4 / MHF 4 to SMA female cable |
| Optional air sensor | Sensirion SEN66 or SEN69C. The SEN69C also measures formaldehyde. |

If you skip the Zigbee coordinator, you only need the Wi-Fi antenna. The two antennas look the same from the outside. The tiny plugs on the boards are different. I use the longer cable for Wi-Fi and the shorter one for Zigbee so I can tell them apart before plugging them in.

My December 2026 estimate for the parts, including the Zigbee coordinator and both antennas, is **about $165**, or **$117** if you have a spare Aura PCB v1.0. The **SEN66 adds about $62** and the **SEN69C about $72**. You only need one if you want the Hub to measure the air itself. These estimates exclude the enclosure, fasteners, shipping and local fees.

## How will firmware updates work?

You’ll be able to update the Hub and your Auras **for free over USB or through the web dashboard**. Once you have the firmware file, you can install it over USB without an internet connection.

On my prototype, I can already tap **Update** on the Hub to download firmware through Aura Link and update the Hub or its Zigbee module. I’m testing the same process for connected Auras, one at a time.

I’m considering two optional Aura Link plans. The prices are estimates.

| Monthly price | What I plan to include |
| --- | --- |
| About $3 | Weather and cloud firmware updates for the Hub and your Auras |
| About $5 total | Everything above, plus remote control and a history of your readings in Link |

The charts and event log you see on the Hub work locally, without a subscription.

## What I’m working on next

- **Aura AQ 2.0** will let you check other rooms and use selected controls from an existing 4.3-inch Aura AQ or 7-inch Aura XL. The [original 1.x firmware](https://github.com/21cncstudio/project_aura) is already open source.
- **Local rules.** I’d like the Hub to switch on the workshop extractor when an Aura picks up a rise in particles.
- **[Screenless satellites](https://aura-aq.com/products/aura-satellites).** Yes, I’m still making the one without a screen. Now I know where to show the readings :)

I also plan to open-source the Home Assistant integration, the dashboard cards and the firmware for future satellites. The Aura Link server code will stay private.

Say your workshop extractor is connected to Home Assistant. How long does it take for PM2.5 to come back down after you switch it on? With the source code for the Aura Room card, you’ll be able to mark the times the extractor was running right on the chart. And you won’t have to wait for me to get around to it.

## I’ll need your help on GitHub again

[Found a bug?](https://github.com/21cncstudio/aura_aq_hub/issues/new?template=bug-report.md) If a light didn’t turn on, tell me whether you paired it directly with the Hub or added it through Home Assistant. That one detail tells me where to start looking.

[Have an idea?](https://github.com/21cncstudio/aura_aq_hub/issues/new?template=feature-request.md) Tell me what you’d like to do in your home or workshop. Once the code is here, please share your fixes and additions too.

[Hub project page](https://aura-aq.com/products/aura-hub) · [MakerWorld story and parts list](https://makerworld.com/en/crowdfunding/467-aura-aq-hub) · [Community discussion](https://makerworld.com/en/community/post/1970413) · [Aura AQ Discord](https://aura-aq.com/discord)

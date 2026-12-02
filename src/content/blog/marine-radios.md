---
title: "Marine Radios"
description: ""
pubDate: 2024-12-19
---

# Marine Radios

Marine communication devices serve distinct ranges and purposes:

* **VHF (Very High Frequency) radios** broadcast short-range messages to nearby stations in coastal areas.
* **HF (High Frequency) radios** broadcast long-range messages across entire continents.
* **Satellite phones** make private, point-to-point calls anywhere in the world.
* **EPIRBs (Emergency Position-Indicating Radio Beacons)** automatically transmit distress signals to alert global rescue services.

## Legislation

The Australian Communications and Media Authority (ACMA) regulates radio communications under the *Radiocommunications Act 1992*.

* **Licensing:** VHF equipment operates under a class license and requires no individual application or fee. Each HF radio requires an individual station license from ACMA.
* **Qualifications:** You must hold a **Short Range Operator Certificate of Proficiency (SROCP)** to operate a VHF radio, and a **Long Range Operator Certificate of Proficiency (LROCP)** to operate an HF radio.
* **Control:** The vessel's master, skipper, or safety officer controls the radio.

## Radio Waves

Frequency measures how many times a wave vibrates per second in hertz (Hz). For example, 10 vibrations per second equals 10 Hz.

Radio waves sit at the lowest frequency end of the electromagnetic spectrum (3 Hz to 3,000 GHz). The International Telecommunication Union (ITU) assigns marine radios to the VHF and HF bands:

| Band | Abbreviation | Frequency | Wave Type | Typical Range |
| :--- | :--- | :--- | :--- | :--- |
| **Very High Frequency** | VHF | 30 – 300 MHz | Ground waves (line-of-sight) | ~3 nm (varies with antenna height) |
| **High Frequency** | HF | 3 – 30 MHz | Sky waves (bounces off ionosphere) | 100 – 400 nm |

## Radio Equipment

### Transmitter and Receiver

A **transmitter** converts electrical signals into radio waves and sends them out through an antenna. A **receiver** captures radio waves and converts them back into electrical signals. Higher transmitter power sends signals further; marine VHF radios cap output at 25 watts.

To block background static when no signal is present, VHF radios use a **squelch** control and HF radios use a **mute** control.

### Antenna

VHF radios use a short vertical whip or rod antenna. HF radios require a much larger antenna paired with an **Antenna Tuning Unit (ATU)**. Because an antenna's electrical opposition (**impedance**) changes with frequency, the ATU matches the radio's impedance to the antenna's impedance to maximize power transfer.

### Power Supply

* **Voltage (V)** measures electrical pressure (how strong the current is). Connecting batteries in **series** increases voltage.
* **Ampere-Hours (Ah)** measure battery capacity (how much energy it stores). Connecting batteries in **parallel** increases capacity.
* **Fuses** protect circuits from excessive current by breaking the connection to prevent overheating and fire. Always replace a blown fuse with the exact rating specified by the manufacturer.

## Coast Stations

Australia operates two HF coast stations—Wiluna (WA) for the west coast and Charleville (QLD) for the east coast. The Rescue Coordination Centre (RCC) in Canberra manages both under the call sign **"RCC Australia"**.

RCC Australia monitors HF voice and Digital Selective Calling (DSC) distress signals 24/7 and broadcasts weather warnings.

| HF Frequency | Purpose |
| :--- | :--- |
| **4125 kHz, 6215 kHz, 8291 kHz** | **Distress and Safety.** Start on the lowest frequency and move up until you make contact. |
| **8176 kHz** | **Navigation Warnings.** Broadcast 3 minutes before each hour (UTC). |

## Limited Coast Stations

Australian states and territories operate VHF limited coast stations under the call sign **"Marine Radio [State Name]"** (e.g., *Marine Radio Victoria*). They monitor VHF distress channels 24/7 and manage local vessel safety, such as trip logging.

| VHF Channel | Purpose |
| :--- | :--- |
| **6** | Ship-to-rescue aircraft |
| **16** | Distress, safety, and calling |
| **72 & 77** | Ship-to-ship (recreational vessels) |
| **73** | Ship-to-shore (recreational vessels) |

## Radio Calls and Messages

A **radio call** establishes contact; a **radio message** delivers the information. Always include your call sign or vessel identification when transmitting. The station you call controls how the exchange proceeds.

### Digital Selective Calling (DSC)

DSC lets you ring a specific radio and propose a working channel before switching to voice. Because DSC sends digital data packets, it cuts through static and weak signals more reliably than voice.

Every DSC radio uses a unique nine-digit **Maritime Mobile Service Identity (MMSI)** number (three country digits plus six unique ID digits). Leading digits identify non-standard stations:

| Leading Digit | Station Type |
| :--- | :--- |
| **0** | Coast station |
| **1** | Search and rescue aircraft |
| **8** | Handheld VHF radio |

* **Sending a distress alert:** Press the dedicated distress button to broadcast your MMSI, GPS position (if connected), and nature of distress automatically.
* **Receiving a distress alert:** Tune to **VHF Channel 16** (or the designated HF distress frequency) and listen for the follow-up voice message.
* **Receiving a routine call:** Switch to the working channel specified in the alert.

### Routine Calls

1. **Select the calling channel:** Tune to VHF Channel 16 or an active HF calling/safety frequency.
2. **Listen first:** Ensure the frequency is clear before transmitting.
3. **Follow the call format:**
   * **Call the station:** State the receiving station's call sign.
   * **Identify yourself:** State your vessel name and call sign.
   * **State your position:** Give your location (e.g., distance and bearing from a landmark).
   * **State your request:** Briefly explain why you are calling.
   * **Suggest a working channel:** Propose a channel for the conversation.
   * **End with "Over":** Signal that you are waiting for a reply.

### Distress and Safety Calls

:::warning
Transmitting false or misleading distress, urgency, or safety messages is a serious offense under the *Radiocommunications Act 1992* and carries severe penalties, including imprisonment.
:::

Broadcast emergency calls to all stations or direct them to a specific station in strict order of priority:

1. **Mayday (Distress):** Immediate threat to life or vessel. Overrides all other transmissions.
2. **Pan-Pan (Urgency):** Urgent situation involving vessel safety or a non-life-threatening medical issue.
3. **Sécurité (Safety):** Important navigational hazards or severe weather warnings.
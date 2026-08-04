# Custom BLE push-to-talk mic — build guide (v2, rechecked)

A solder-free wearable mic + button that talks to your Mac mini over Bluetooth Low Energy via a small always-on relay, which forwards to OpenClaw/Claude and plays the reply back through the Mac mini's speakers.

**Important correction from rechecking:** the XIAO nRF52840 Sense is sold in two versions — with pin headers unsoldered (bare pads, needs a soldering iron) and **pre-soldered** (headers already attached, plugs straight into a socket). For a no-solder build you must specifically order the **pre-soldered** version — the plain listing defaults to unsoldered on some stores. I've linked the correct one below.

## 1. Verified shopping list

| Part | Confirms | Link | Price |
|---|---|---|---|
| Seeed XIAO nRF52840 Sense — **Pre-Soldered** | Headers already attached, no solder needed | [seeedstudio.com](https://www.seeedstudio.com/Seeed-Studio-XIAO-nRF52840-Sense-Pre-Soldered-p-6330.html) | ~$20-25 |
| Seeed XIAO Expansion Board | Officially listed as compatible with the nRF52840 Sense; has a built-in user button and a plug-in JST 2.0mm battery port | [RobotShop](https://www.robotshop.com/products/seeed-studio-xiao-expansion-board) / [Amazon](https://www.amazon.com/Seeeduino-Expansion-Prototyping-peripherals-Soldering/dp/B08P4GPR6M) / [Seeed wiki (docs)](https://wiki.seeedstudio.com/Seeeduino-XIAO-Expansion-Board/) | ~$9-15 |
| Lithium Ion Polymer Battery — 2A (3.7V, 2000mAh) | Explicitly a 2-pin JST connector, 2.0mm spacing — matches the expansion board's battery port exactly | [seeedstudio.com](https://www.seeedstudio.com/Lithium-Ion-polymer-Battery-2A-p-603.html) | ~$8-12 |
| A standard ESP32 DevKit board (any WROOM-32 based board) | The always-on relay — plugs into a wall outlet, bridges BLE to WiFi. No special variant needed; widely sold (Amazon, Mouser, Digikey, BerryBase). | search "ESP32 DevKit" | ~$5-10 |
| Small project box (optional) | Just to hold it together | — | ~$0-10 |

**Total: roughly $40-60.**

A note on the battery: 2000mAh is larger than strictly necessary (I'd originally suggested 300-500mAh), but it's the specific product on Seeed's own store I can confirm has the exact matching connector — and more capacity only helps your battery-life goal. If you want something physically smaller, search Seeed's store for other listings explicitly stating "JST 2.0mm" (not JST 1.0 — that's a different, incompatible connector pitch some of their smaller batteries use).

## 2. Physical assembly — step by step

1. **Unbox the pre-soldered XIAO nRF52840 Sense.** You should see two rows of pins already attached along the long edges.
2. **Plug the XIAO into the Expansion Board.** Line it up so it sits centered between the two female header rows on the board — not pushed to one side. Press down firmly and evenly until it's fully seated. (Seeed's own instructions stress the centering — an off-center fit can bend pins.)
3. **Connect a USB-C cable** from the Expansion Board to your computer. You should see a power LED light up on the board — that's your first confirmation the connection is good.
4. **Plug the battery's JST connector into the Expansion Board's battery port.** The connector is keyed (shaped) so it only fits one orientation — you can't get this wrong.
5. That's the entire physical build. No tools required beyond your hands.
6. **The ESP32 relay board** just needs a USB power adapter plugged into a wall outlet somewhere central in your apartment — no assembly needed there either.

One thing to confirm yourself once it arrives: the exact GPIO pin number for the Expansion Board's built-in user button. I can point you to the right hardware, but the precise pin label is best read off Seeed's own pinout diagram on the [Expansion Board wiki page](https://wiki.seeedstudio.com/Seeeduino-XIAO-Expansion-Board/) once you have it in hand, rather than me guessing a number I can't verify — board revisions occasionally shift pin assignments.

## 3. Firmware toolchain setup

1. Install the **Arduino IDE** (free, from arduino.cc).
2. In Arduino IDE → Preferences, add Seeed's board manager URL (on the Expansion Board wiki page) and install the **Seeed nRF52 Boards** package via Boards Manager.
3. Select **Seeed XIAO nRF52840 Sense** as your board, and the correct USB port under Tools.
4. Install two libraries via Library Manager:
   - **PDM** — reads the onboard microphone (same library used on the Arduino Nano 33 BLE Sense, which shares this mic hardware).
   - **ArduinoBLE** — handles the Bluetooth Low Energy peripheral role.
5. Upload the IDE's built-in "Blink" example first, just to confirm the toolchain and board selection actually work before writing any custom code.

## 4. Wearable firmware — logic outline

```cpp
#include <PDM.h>
#include <ArduinoBLE.h>

const int BUTTON_PIN = /* confirm against the Expansion Board pinout diagram */;
BLEService voiceService("180A"); // placeholder UUID — use your own
BLECharacteristic audioChar("2A19", BLEWrite | BLENotify, 512);

short sampleBuffer[512];
volatile bool recording = false;

void setup() {
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  PDM.onReceive(onAudioData);
  PDM.begin(1, 16000); // mono, 16kHz — good enough for speech-to-text
  BLE.begin();
  BLE.setLocalName("VoiceMic");
  BLE.setAdvertisedService(voiceService);
  voiceService.addCharacteristic(audioChar);
  BLE.addService(voiceService);
  BLE.advertise();
}

void loop() {
  BLEDevice central = BLE.central();
  bool pressed = (digitalRead(BUTTON_PIN) == LOW);

  if (pressed && !recording) {
    recording = true;
    // begin sending audio notifications as they arrive
  }
  if (!pressed && recording) {
    recording = false;
    // send an "end of clip" marker
  }
}

void onAudioData() {
  if (!recording) return;
  int bytesAvailable = PDM.available();
  PDM.read(sampleBuffer, bytesAvailable);
  audioChar.writeValue((uint8_t*)sampleBuffer, bytesAvailable);
}
```

This is a starting skeleton, not drop-in-ready code — the exact button pin, characteristic UUIDs, and chunking will need adjusting once you're working with the real board. Treat this as the shape of the logic.

## 5. The relay (ESP32, always plugged in)

Runs two things at once:
- A **BLE central** role that connects to your wearable and receives the audio notifications
- A **WiFi client** that POSTs the assembled audio clip to your Mac mini's endpoint (`http://mac-mini.local:8000/listen`)

Arduino's `NimBLE-Arduino` library handles the BLE central side on ESP32; standard `HTTPClient` handles the WiFi POST. This board's whole job is: wait for a BLE notification burst from the wearable, buffer it, POST it, done.

## 6. Mac mini side (recap)

A small Python service that receives the POSTed audio, runs it through local Whisper for transcription, hands the transcript to OpenClaw (which can call Claude), converts the reply to speech, and plays it through the Mac mini's own speakers. Run it as a `launchd` service so it survives reboots.

## 7. Recommended build order — test each piece before combining

1. Flash "Blink" to confirm the toolchain works (step 3.5 above).
2. Test the mic alone — record and print sample data over serial, confirm you're capturing real audio.
3. Test BLE alone — advertise and confirm you can see/connect to it from a BLE scanner app on your phone (e.g. "nRF Connect").
4. Get the ESP32 relay receiving *something* over BLE (even just a counter) and forwarding it over WiFi, to prove that leg works.
5. Combine: real audio from the wearable → relay → Mac mini → Whisper → OpenClaw → TTS → played locally.
6. Only once the whole loop works reliably, add deep sleep + wake-on-button to the wearable firmware for long battery life — an optimization on top of a working system, not a prerequisite.
7. Battery-test the finished device to see where it actually lands.

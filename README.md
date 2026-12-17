# AquaDose — Smart Water Quality Monitoring & Automated Sample Handling System

Web dashboard and ESP32 DevKit V1 firmware for **AquaDose**. The ESP32 uses **WiFiManager** to join any mobile hotspot and prints its dynamically assigned IP address to the Serial Monitor, while the dashboard lets you enter and save any ESP32 IP dynamically without editing frontend code.

---

## 1. Project Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Standalone responsive web dashboard with dynamic ESP32 IP connection settings (`localStorage`), live sensor cards, 50-sample Canvas graphs, system/pump controls, and Golden Comet cursor. |
| `AquaDose_ESP32/AquaDose_ESP32.ino` | Complete ESP32 Arduino sketch (WiFiManager hotspot provisioning, REST API with CORS, ADS1115 pH, GPIO34 Turbidity, DS18B20 Temp, `/api/system`, and 10-second pump safety interlocks). |
| `AquaDose_ESP32/web_page.h` | C++ `PROGMEM` header containing the exact `index.html` wrapped in a raw string literal so the ESP32 can also serve the UI directly at `http://<ESP32-IP>/`. |

---

## 2. Hardware Pin Assignments

All pins match your hardware schematic without modification:

| Component | ESP32 Pin / Address | Notes |
| :--- | :--- | :--- |
| **ADS1115 (16-bit ADC)** | `0x48` (I2C) | Configured explicitly via `Wire.begin(23, 5)` |
| **I2C SDA** | `GPIO23` | Connected to ADS1115 SDA |
| **I2C SCL** | `GPIO5` | Connected to ADS1115 SCL (keep pull-up to 3.3V) |
| **pH Sensor Analog Out** | `ADS1115 A0` | Sampled at `GAIN_ONE` (±4.096 V range) |
| **Turbidity Sensor Analog Out** | `GPIO34` | ADC1_CH6 (input-only, Wi-Fi compatible) |
| **DS18B20 Temperature Data** | `GPIO4` | Requires a **4.7 kΩ pull-up resistor** to 3.3V |
| **Mini Pump MOSFET Gate** | `GPIO26` | Through **220 Ω** resistor to IRLZ44N Gate (common GND) |
| **Peristaltic Pump MOSFET Gate** | `GPIO27` | Through **220 Ω** resistor to IRLZ44N Gate (common GND) |

> **Hardware Protection Tip:** For IRLZ44N MOSFET drivers driving DC pumps, add a **10 kΩ pull-down resistor** from each Gate to GND (prevents floating activation during reset) and a **flyback diode** (e.g., 1N5819 or 1N4007) across each pump's terminals to suppress inductive voltage spikes. Ensure GPIO34 and ADS1115 inputs stay within their safe supply voltage limits (use a resistor divider if a sensor outputs up to 5 V).

---

## 3. Instructions to Upload Firmware & Connect (Any Hotspot)

### Step A: Install ESP32 Board & Libraries in Arduino IDE
1. Open **Arduino IDE** (v2.x or v1.8.19+).
2. Add ESP32 board support (if not already installed):
   - Go to **File → Preferences → Additional Boards Manager URLs** and add:
     `https://espressif.github.io/arduino-esp32/package_esp32_index.json`
   - Go to **Tools → Board → Boards Manager**, search **esp32**, and install **esp32 by Espressif Systems**.
3. Install the 4 required libraries via **Sketch → Include Library → Manage Libraries**:
   - **WiFiManager** (by tzapu)
   - **Adafruit ADS1X15** (by Adafruit)
   - **OneWire** (by Paul Stoffregen)
   - **DallasTemperature** (by Miles Burton)

### Step B: Flash & Provision Wi-Fi via WiFiManager
1. Open `AquaDose_ESP32/AquaDose_ESP32.ino` in Arduino IDE (`web_page.h` loads automatically as a second tab).
2. Select **Tools → Board → ESP32 Dev Module** (or **DOIT ESP32 DEVKIT V1**), select the USB **Port**, and click **Upload**.
3. Open **Serial Monitor** at `115200` baud.
4. If no hotspot is saved yet (or the previous hotspot is out of range), the ESP32 starts the **WiFiManager setup AP** (`AquaDose-Setup` / password `aquadose123` at `192.168.4.1`). Connect to it, select your mobile hotspot, and enter its Wi-Fi credentials.
5. Once connected to your hotspot, note the **ESP32 IP Address** printed in Serial Monitor (for example `192.168.1.105`).

### Step C: Connect Dashboard to the Dynamic ESP32 IP
1. Connect your laptop or phone to the **same mobile hotspot** as the ESP32.
2. Open the AquaDose website (from `http://localhost:8080`, local `index.html`, `http://<ESP32-IP>/`, or external hosting).
3. Enter the ESP32 IP from Serial Monitor into the **ESP32 IP** field (e.g. `192.168.1.105`) and click **Connect**.
4. Keep **Save IP** checked to store the IP in browser `localStorage` so it restores automatically next time.
5. **External HTTPS Hosting Note (e.g., GitHub Pages):** Browsers block `https://` pages from fetching plain `http://192.168.x.x` (Mixed Content + Private Network Access). Ensure your ESP32 sends CORS headers (`Access-Control-Allow-Origin: *` and `Access-Control-Allow-Private-Network: true`, already included in `AquaDose_ESP32.ino`) and open the dashboard over HTTP (`http://localhost:8080` or `http://<ESP32-IP>/`) or allow insecure content for that site if testing from HTTPS.

---

## 4. How `index.html` Is Embedded Into the ESP32 Firmware

The ESP32 uses its built-in flash memory (`PROGMEM`) via `AquaDose_ESP32/web_page.h` so you do **not** need SPIFFS/LittleFS uploader plugins:

```cpp
const char INDEX_HTML[] PROGMEM = R"AQUADOSE_HTML(
  <!-- Entire contents of index.html -->
)AQUADOSE_HTML";
```

When a browser requests `http://192.168.4.1/`, `handleRoot()` calls:

```cpp
server.send_P(200, "text/html", INDEX_HTML);
```

### Updating the Website Inside ESP32 Firmware
If you edit `index.html`:
1. Copy the entire contents of `index.html`.
2. Open `AquaDose_ESP32/web_page.h` and paste it between `R"AQUADOSE_HTML(` and `)AQUADOSE_HTML";`.
3. Alternatively, run this PowerShell command from the project root to regenerate `web_page.h` automatically:
   ```powershell
   $html = Get-Content -Raw -Encoding UTF8 "index.html"
   $header = "#pragma once`n#include <pgmspace.h>`n`nconst char INDEX_HTML[] PROGMEM = R`"AQUADOSE_HTML(`n$html)AQUADOSE_HTML`";"
   [System.IO.File]::WriteAllText((Join-Path (Get-Location) "AquaDose_ESP32\web_page.h"), $header, [System.Text.UTF8Encoding]::new($false))
   ```
4. Re-upload `AquaDose_ESP32.ino` to the ESP32.

---

## 5. Golden Comet & Click-Burst Cursor Animation

The custom interactive cursor effect is implemented in `index.html` on `<canvas id="cursorCanvas">` (`position: fixed; inset: 0; pointer-events: none; z-index: 9999`) while keeping the native system pointer visible at all times:

1. **Golden Comet Mouse Trail (`~400 ms` Lifetime)**:
   - On desktop `pointermove` (`e.pointerType !== "touch"`), interpolated glowing circular particles in `#f59e0b` (amber) and `#fbbf24` (bright gold) spawn along the cursor path with canvas `shadowBlur` glow, varying radii, and smooth elapsed-time (`dt`) shrinking and fading over `400 ms`.
2. **Golden Click-Burst Effect**:
   - On `pointerdown`, 18–25 radial micro-sparks in `#f59e0b` and `#fbbf24` launch outward with randomized speeds, gentle friction deceleration, glow, and overlapping multi-burst support without blocking buttons, forms, links, scrolling, or native `<select>` dropdowns.
3. **Performance & Device Handling**:
   - Uses `requestAnimationFrame` with `devicePixelRatio` scaling, removes expired particles immediately, sleeps (`rafId = null`) when no particles remain, handles window resizing, respects `prefers-reduced-motion: reduce`, and keeps touch gestures unobstructed.

---

## 6. Calibration Values You Must Update

Calibration constants are grouped in **Section 3** of `AquaDose_ESP32/AquaDose_ESP32.ino` and in `TURBIDITY_CONFIG` inside `index.html`:

| Constant | Default | How to Calibrate |
| :--- | :--- | :--- |
| `PH_NEUTRAL_VOLTAGE` | `2.500f` V | Rinse probe in distilled water, place in **pH 7.00 buffer**, wait 60s, read `phVoltage` on the dashboard, and set `PH_NEUTRAL_VOLTAGE` to that value. |
| `PH_SLOPE_V_PER_PH` | `-0.170f` V/pH | Place probe in **pH 4.00 buffer**, record voltage `V_pH4`, then compute `(V_pH4 - PH_NEUTRAL_VOLTAGE) / (4.00 - 7.00)`. Update `PH_SLOPE_V_PER_PH` with that result. |
| `PH_OFFSET` | `0.00f` pH | Optional fine trim if a calibrated reference check differs by a constant offset. |
| `TURBIDITY_CONFIG.CLEAR_THRESHOLD_VOLTS` (`index.html`) / `TURB_CLEAR_THRESHOLD_V` (`.ino`) | `1.30` V | Initial experimental reference: Clear ≈ `1.61 V`, Muddy ≈ `0.89–0.97 V`. Adjust after measuring your clear and cloudy water samples in the testing chamber. |
| `TURBIDITY_CONFIG.COMPARISON_DIRECTION` (`index.html`) | `"gte"` | `"gte"` treats `voltage >= threshold` as `CLEAN / CLEAR`; switch to `"lte"` if your turbidity sensor polarity decreases voltage in clear water. |
| `TEMP_OFFSET_C` | `0.00f` °C | Compare DS18B20 reading against a calibrated thermometer in water and enter any constant difference. |

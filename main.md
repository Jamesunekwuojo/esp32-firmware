# Master Reference: Uploading & Debugging ESP32 on Fedora Linux

This document preserves the exact chronological troubleshooting path, terminal commands, and configuration fixes required to program generic ESP32 NodeMCU development boards under a Fedora environment.

---

## Phase 1: Understanding Bootloader Mode (The Foundation)

An ESP32 must be forced into a special state called **Bootloader Mode (Download Mode)** to accept new code.

On generic NodeMCU clone boards, this requires a precise manual button sequence because the built-in auto-reset circuitry often lacks enough capacitance to trigger automatically.

### The Physical Button Sequence

1. Locate the two buttons on the left side of your board (near the USB-C port):

   * **BOOT (IO0):** Located on the bottom-left corner.
   * **EN (RST):** Located on the top-left corner.

2. **Press and hold** the **BOOT** button.

3. While keeping it held down, **press and release** the **EN** button once.

4. **Release** the **BOOT** button.

> **Note:** There is **no physical sign** on the board itself (no blinking LEDs or color changes) to indicate success. The onboard red **`PWR`** LED will simply stay solid red.

---

## Phase 2: System Preparation & Fedora OS Permissions

Before your computer can talk to the board, your Fedora user account must be granted permission to read and write to the system's hardware communication ports.

Without this, software utilities can crash with access-denied errors.

### 1. Add Your User to the `dialout` Group

Open your Fedora terminal and run:

```bash
sudo usermod -aG dialout $USER
```

### 2. Log Out and Log Back In

**Crucial:** You must completely log out of your Fedora graphical desktop session and log back in, or restart your PC, for the permission changes to take effect.

### Verifying the USB Connection Link

When you plug the ESP32 into your computer via a USB cable, Fedora uses a kernel driver to hook into the onboard USB-to-UART converter chip, typically the **CH341**.

To check if your system sees it, use the real-time kernel log monitor:

```bash
sudo dmesg -w
```

When you plug the board in, your terminal will print out a block of text confirming the device connection.

Look for lines similar to:

```text
usb 1-2: Product: USB Serial
ch341 1-2:1.0: ch341-uart converter detected
usb 1-2: ch341-uart converter now attached to ttyUSB0
```

This tells you that your board's system port designation is:

```text
/dev/ttyUSB0
```

> **Note:** Running `dmesg` will not change or show new text when you press the BOOT/EN buttons. The CH341 USB chip stays powered on and attached to Linux the whole time; only the internal ESP32 microcontroller resets.

---

## Phase 3: Hardware Verification via Native Terminal

To absolutely prove your board has successfully entered bootloader mode before touching the Arduino IDE, you can stream the raw serial data directly inside a Fedora terminal.

### 1. List Active USB Serial Ports

Run:

```bash
ls /dev/ttyUSB*
```

This should show something similar to:

```text
/dev/ttyUSB0
```

### 2. Open the Serial Communication Stream

Run:

```bash
stty -F /dev/ttyUSB0 115200 raw && cat /dev/ttyUSB0
```

This binds the port communication speed to **115200 baud** and reads the incoming text stream natively.

### 3. Enter Bootloader Mode

Perform the physical button sequence:

**Hold BOOT → Tap EN → Release BOOT**

### 4. Verify the Bootloader Message

Look at your terminal.

A successful bootloader transition should output a message similar to:

```text
rst:0x1 (POWERON_RESET),boot:0x3 (DOWNLOAD_BOOT(UART0/UART1/SDIO_REI_REO_V2))
waiting for download
```

The important part is:

```text
DOWNLOAD_BOOT
```

and:

```text
waiting for download
```

This indicates that the ESP32 is waiting for firmware to be uploaded.

### 5. Stop the Serial Stream

Press:

```text
Ctrl + C
```

to stop listening and close the stream.

---

## Phase 4: Setting Up and Correcting the Arduino IDE

If your Arduino IDE tries to upload and throws this specific error profile:

```text
dfu-util: No DFU capable USB device available
Failed uploading: uploading error: exit status 74
```

it usually means you have the wrong board selected.

The IDE is attempting to look for a native USB device protocol (DFU), used by boards such as the **Arduino Nano ESP32**, rather than using the standard serial upload utilities required by a generic ESP32 development board.

### Step 1: Add the Espressif Board Repository Index

1. In the Arduino IDE, open:

   **File > Preferences**

2. Locate the text input field labeled:

   **Additional Boards Manager URLs**

3. Paste the official Espressif board package URL:

```text
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```

4. Click **OK**.

---

### Step 2: Install the ESP32 Board Platform

1. Navigate to:

   **Tools > Board > Boards Manager...**

2. In the search field at the top of the sidebar, type:

```text
ESP32
```

3. Locate:

   **esp32 by Espressif Systems**

4. Click **Install**.

---

### Step 3: Configure the Correct Board Profile

Before compiling, open the **Tools** menu and explicitly confirm that your active configuration parameters match these targets:

* **Tools > Board > esp32 > ESP32 Dev Module**
* **Tools > Port > `/dev/ttyUSB0`**
* **Tools > Programmer > esptool**

> **Important:** The exact available options can vary slightly between Arduino IDE and ESP32 core versions. The key configuration is that the board must be configured as a generic **ESP32 Dev Module** rather than a board that expects DFU/native USB uploading.

---

## Phase 5: Executing the Upload Sequence

With permissions, configurations, and connections aligned, you can now push your application firmware onto the ESP32 flash storage.

### 1. Start the Upload

Click the main **Upload (Arrow Icon)** in the top-left corner of the Arduino IDE.

### 2. Watch the Upload Connection

If the upload process becomes stuck on a connecting loop such as:

```text
Connecting........__________.....
```

immediately execute the manual hardware override:

**Hold BOOT → Tap EN → Release BOOT**

### 3. Monitor the Upload Progress

The IDE terminal log should switch over to firmware-writing progress, for example:

```text
Writing at 0x00010000... [===>                          ]  14.5%
Writing at 0x0010c7b0... [==============================] 100.0%
Wrote 1034160 bytes (676902 compressed) at 0x00010000...
Verifying written data...
Hash of data verified.
Hard resetting via RTS pin...
```

The important success indicators are:

```text
100.0%
```

followed by:

```text
Verifying written data...
Hash of data verified.
```

This means the firmware was successfully written and verified.

---

## Phase 6: Post-Upload Reset & Application Debugging

After the flash process completes, the ESP32 may remain in an idle or bootloader state depending on the upload sequence.

### 1. Wake Up the Microcontroller

Press and release the physical **EN (RST)** button on the top-left corner of the board once.

This resets the processor and allows it to run the newly uploaded application firmware.

---

### 2. Read Output via Serial Monitor

1. Press:

```text
Ctrl + Shift + M
```

to launch the **Serial Monitor** inside the Arduino IDE.

2. Check the lower-right baud-rate dropdown menu.

3. Set it to:

```text
115200
```

or match whatever communication speed is defined inside your code:

```cpp
Serial.begin(115200);
```

4. Reset the ESP32 if necessary by pressing the **EN** button.

You may initially see messy or unreadable characters such as:

```text
ï¿½ï¿½â–¡...
```

These can be caused by the ESP32 boot ROM output using a different baud rate.

Your actual application output should appear afterward at the baud rate configured by your program.

---

## Phase 7: Handling Network Troubleshooting Errors

If your debugging terminal repeatedly prints an error such as:

```text
WiFi Connection Failed.
E (3030901) wifi:sta is connecting, cannot set config
```

this indicates a **software/network initialization problem**, rather than necessarily being a hardware or upload problem.

The ESP32 may still be attempting to connect while your code is trying to modify its Wi-Fi configuration.

### Recommended Clean Wi-Fi Initialization

Modify the structure of your `void setup()` function to explicitly place the ESP32 into station mode and disconnect any existing connection before starting a new connection:

```cpp
void setup() {
  Serial.begin(115200);

  // Force a clean network slate state
  WiFi.mode(WIFI_STA);
  WiFi.disconnect();
  delay(100);

  // Configuration strings must exactly match case sensitivity
  const char* ssid = "YOUR_WIFI_2.4GHZ_NAME";
  const char* password = "YOUR_WIFI_PASSWORD";

  WiFi.begin(ssid, password);

  // ... rest of your setup program ...
}
```

### Important Wi-Fi Consideration

The ESP32 hardware used in this setup relies on **2.4 GHz Wi-Fi**.

Therefore, if your router or access point provides only a **5 GHz network**, the ESP32 will not be able to connect to it.

Make sure the Wi-Fi network you provide to:

```cpp
WiFi.begin(ssid, password);
```

is a 2.4 GHz-compatible network.

---

# Quick Troubleshooting Flow

When the ESP32 refuses to upload, follow this order:

```text
1. Connect ESP32 via USB
        ↓
2. Check Linux detects /dev/ttyUSB0
        ↓
3. Confirm dialout permissions
        ↓
4. Select ESP32 Dev Module
        ↓
5. Select /dev/ttyUSB0
        ↓
6. Start Upload
        ↓
7. If "Connecting..." hangs:
        ↓
8. Hold BOOT → Tap EN → Release BOOT
        ↓
9. Confirm firmware reaches 100%
        ↓
10. Press EN to reset
        ↓
11. Open Serial Monitor at 115200
        ↓
12. Debug application/Wi-Fi errors
```

## Essential Commands Reference

### Check the serial port

```bash
ls /dev/ttyUSB*
```

### Monitor kernel USB messages

```bash
sudo dmesg -w
```

### Listen to the ESP32 serial output

```bash
stty -F /dev/ttyUSB0 115200 raw && cat /dev/ttyUSB0
```

### Add the current user to `dialout`

```bash
sudo usermod -aG dialout $USER
```

---

# Critical Hardware Sequence to Remember

Whenever the ESP32 refuses to enter upload mode, remember:

> **HOLD BOOT → TAP EN → RELEASE BOOT**

This is the most important physical procedure for manually forcing the generic ESP32 development board into its UART download/bootloader mode.

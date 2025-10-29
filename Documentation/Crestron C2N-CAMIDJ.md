# **Crestron C2N-CAMIDJ: Digital Joystick Camera Controller**

**Operations Guide (Based on DOC. 6341\)**

## **1\. Introduction**

### **Functions and Features**

The Crestron C2N-CAMIDJ Digital Joystick Camera Controller is a professional joystick controller designed for a Crestron 2-Series control system network (Cresnet). It provides a high-performance user interface for the remote operation of networked cameras and lenses.  
**Functional Summary:**

* **Intuitive three-axis joystick:**  
  * Pan: left/right  
  * Tilt: up/down  
  * Zoom: twist to zoom in/out  
* **Two thumb switches on joystick:** Selects high/low speed mode.  
* **Side-mounted encoder wheel:** Provides quick adjustment for:  
  * Pan speed  
  * Tilt speed  
  * Zoom speed  
  * Focus  
  * Iris (aperture)  
* **Six function pushbuttons:** Selects the function for the encoder wheel and lens.  
* **Twelve programmable general-purpose buttons:** Used for camera selection, presets, and custom functions.  
* **Feedback LEDs:** Provide status indication for selected functions and speeds.  
* **Two-digit display:** Shows speed scaling (00-99) or function status ("FC" for Focus, "AP" for Aperture).

The CAMIDJ can be used alone or with a Crestron touchpanel. It is ideal for Crestron's pan/tilt heads and lens interfaces but also supports third-party pan/tilt heads and integrated PTZ (pan/tilt/zoom) cameras within a Crestron system.  
Speed modes (HIGH/LOW) are selected by the joystick thumb switches. The encoder wheel adjusts the scaling values for these speeds, which are stored in the control system's CamiDJ Interface Module, not in the joystick itself.  
The encoder wheel defaults to FOCUS control. If no adjustments are made for approximately 20 seconds, the wheel function reverts to FOCUS.  
The 12 general-purpose buttons are programmable via the Cresnet network for functions like camera selection or preset recall.

## **2\. Specifications**

| SPECIFICATION | DETAILS |
| :---- | :---- |
| **Cresnet Power Usage** | 4 Watts (0.17 Amps @ 24 VDC) |
| **Default Net ID** | OD |
| **Control System Update Files** | 2-Series Control System: Version 2.004.CUZ or later |
| **C2N-CAMIDJ Firmware** | C2N-CAMIDJvx.xxx.x.upg or later |
| **Controls** |  |
|     Function buttons | (6) pushbuttons select encoder wheel function and lens functions |
|     Joystick thumb switches | (2) select high/low speed positioning mode |
|     General purpose buttons | (12) programmable pushbuttons |
|     SETUP button | (1) rear-panel pushbutton for network ID setup |
|     Encoder wheel | (1) controls lens focus, manual iris, and speed factors |
|     Joystick | (1) three-axis (pan, tilt, zoom) |
| **Operating Temperature** | $41^{\\circ}$ to 122°F (5° to $50^{\\circ}C$) |
| **Humidity** | 10% to 90% RH (non-condensing) |
| **Dimensions** |  |
|     Width | 9.44 in (23.98 cm) |
|     Height | 5.33 in (13.54 cm) |
|     Depth | 7.71 in (19.58 cm) |
| **Weight** | 3.2 lb (4.5 kg) |

## **3\. Physical Description**

### **Controls and Indicators**

#### **Top Panel**

* **Joystick:** 3-axis control for Pan (left/right), Tilt (up/down), and Zoom (twist).  
  * **High Speed / Low Speed thumb switches:** Located on top of the joystick handle.  
* **Encoder Wheel:** Side-mounted rotating knob. Used with function switches to adjust speeds, focus, and iris.  
* **2-Digit, 7-Segment Display:**  
  * Shows speed scaling (0-99) for pan, tilt, or zoom.  
  * Shows "FC" for Focus mode.  
  * Shows "AP" for manual Iris (Aperture) mode.  
* **LED Indicators:**  
  * **PWR (green):** Illuminates when \+24 VDC power is supplied.  
  * **NET (yellow):** Illuminates when communicating with the control system.  
  * **SPEED HIGH (red):** Indicates high-speed mode is selected.  
  * **SPEED LOW (red):** Indicates low-speed mode is selected.  
* **Function Buttons (with LED indicators):**  
  * **FOCUS:** Selects encoder wheel for lens focus control (default function).  
  * **ZOOM:** Selects encoder wheel for zoom speed scaling.  
  * **PAN:** Selects encoder wheel for pan speed scaling.  
  * **TILT:** Selects encoder wheel for tilt speed scaling.  
* **IRIS Buttons (with LED indicators):**  
  * **AUTO:** Puts lens iris control in auto mode (controlled by camera).  
  * **MANUAL:** Puts lens iris control in manual mode (controlled by encoder wheel).  
* **Programmable Pushbuttons:**  
  * Twelve (12) buttons with associated LEDs for custom functions (e.g., camera select, preset recall).

#### **Rear Panel**

* **NET Port:** 4-pin terminal block for Cresnet connection (24, Y, Z, G).  
* **SETUP button:** Recessed button used for setting the Net ID.  
* **SETUP LED (red):** Used during Net ID setup.

## **4\. Setup**

### **Network Wiring**

* **Use Crestron Certified Wire** for all Cresnet wiring.  
* Cresnet wiring must consist of two twisted pairs:  
  * Pair 1: \+24V (red) and GND (black)  
  * Pair 2: Y (yellow) and Z (blue)  
* Use the Crestron Power Calculator to ensure sufficient power.  
* Calculate wire gauge using the resistance equation: R \< 40,000 / (L \* P)  
  * R \= Resistance (from wire gauge table)  
  * L \= Length of run in feet  
  * P \= Cresnet power usage of the entire run

### **Identity Code (Net ID)**

Each Cresnet device requires a unique Net ID (a two-digit hexadecimal number from 03 to FE). The C2N-CAMIDJ's default Net ID is **OD**.  
The Net ID must be set on the hardware and match the ID in the SIMPL Windows program.

#### **Method A (Cresnet Address-Settable ID)**

Use for 2-Series CUZ versions prior to 3.008, or if only one device is connected.

1. Connect **only** the C2N-CAMIDJ to the control system.  
2. Open Crestron Viewport.  
3. Select Functions | Set Network ID.  
4. Select the CAMIDJ from the list.  
5. Choose the new Net ID and click Set ID.  
6. Verify the new ID and close the window.  
7. Repeat for each CAMIDJ, connecting them one at a time.

#### **Method B (Touch Settable IDs \- TSID)**

Use for 2-Series CUZ version 3.029 or later. Allows setting IDs with all devices connected.

1. Connect all devices to the control system.  
2. Open Crestron Viewport (version 3.35 or later).  
3. Select Functions | Assign Cresnet ID by Serial Number.  
4. Click Search for Touch Settable Devices.  
5. Enter the device's Serial Number or TSID. The device will be highlighted.  
6. Enter the desired Cresnet ID and click OK.

### **Hardware Hookup**

Connect the 4-pin NET connector on the CAMIDJ to the Cresnet network. Ensure adequate power is supplied.

## **5\. Programming**

Requires Crestron SystemBuilder or SIMPL Windows.

### **Software Requirements**

* **SIMPL Windows:** 2.05.22 or later  
* **Crestron Database:** 16.4.4 or later  
* **SIMPL+ Cross Compiler:** 1.1

### **Programming with SIMPL Windows**

1. Add the C2N-CAMIDJ to your system in Configuration Manager by dragging it from the Cresnet Control Modules \> Cresnet Camera Control Modules folder onto a C2Net-Device slot.  
2. Double-click the device to open the "Device Settings" window.  
3. Select the Net ID tab and set the Net ID to match the hardware (e.g., OD).

### **Signal Types**

Signals interconnect the various devices and logic symbols. They can be one of three types, color-coded in SIMPL Windows (Digital=Blue, Analog=Red, Serial=Black).

* **Digital Signals:** Contains one bit of information (1 or 0). Represents logical true/false, on/off, or high/low states.  
* **Analog Signals:** Can vary continuously in value. Contains 16 bits of information (a value from 0 to 65535). Used for non-discrete controls like volume, lighting dimmers, or pan/tilt positioning.  
* **Serial Signals:** Also contains 16 bits, but the value is used as a pointer to a location in memory that contains a string of characters (text).

### **C2N-CAMIDJ SIMPL Windows Symbol (Input/Output Signals)**

This section provides a detailed description of each signal on the C2N-CAMIDJ symbol. Descriptions often refer to the CamiDJ Interface Module which is provided in the example program.

#### **Digital Inputs (to the C2N-CAMIDJ)**

* **\<IrisAutoLED-F\>:** Activates the LED feedback of the IRIS AUTO button for as long as the input is high.  
  * *Module Use:* Connected to the {{IrisAutoLED-F\>\>C2N-CAMIDJ}} output of the module. Indicates iris auto adjust mode is selected.  
  * *Logic:* High/1 (level sensitive) \= Activate LED; Low/0 \= Release LED.  
* **\<IrisManualLED-F\>:** Activates the LED feedback of the IRIS MANUAL button.  
  * *Module Use:* Connected to {{IrisManualLED-F\>\>C2N-CAMIDJ}}. Indicates iris manual adjust mode is selected. The unit stays in this mode while the encoder wheel is rotated. If no rotation occurs for 20 seconds, it reverts to focus mode, and this LED will blink. The button must be pressed again to re-enter manual mode.  
  * *Logic:* High/1 (level sensitive) \= Activate LED; Low/0 \= Release LED.  
* **\<FocusLED-F\>:** Activates the LED feedback of the FOCUS button.  
  * *Module Use:* Connected to {{FocusLED-F\>\>C2N-CAMIDJ}}. Indicates focus adjust mode is selected. This is the default mode and the unit will revert to it after a 20-second timeout from other modes.  
  * *Logic:* High/1 (level sensitive) \= Activate LED; Low/0 \= Release LED.  
* **\<ZoomLED-F\>:** Activates the LED feedback of the ZOOM button.  
  * *Module Use:* Connected to {{ZoomLED-F\>\>C2N-CAMIDJ}}. Indicates zoom speed adjust mode is selected. Reverts to focus after 20-second timeout.  
  * *Logic:* High/1 (level sensitive) \= Activate LED; Low/0 \= Release LED.  
* **\<PanLED-F\>:** Activates the LED feedback of the PAN button.  
  * *Module Use:* Connected to {{PanLED-F\>\>C2N-CAMIDJ}}. Indicates pan speed adjust mode is selected. Reverts to focus after 20-second timeout.  
  * *Logic:* High/1 (level sensitive) \= Activate LED; Low/0 \= Release LED.  
* **\<TiltLED-F\>:** Activates the LED feedback of the TILT button.  
  * *Module Use:* Connected to {{TiltLED-F\>\>C2N-CAMIDJ}}. Indicates tilt speed adjust mode is selected. Reverts to focus after 20-second timeout.  
  * *Logic:* High/1 (level sensitive) \= Activate LED; Low/0 \= Release LED.  
* **\<SpeedHighLED-F\>:** Activates the SPEED HIGH feedback indicator.  
  * *Module Use:* Connected to {{SpeedHighLED-F\>\>C2N-CAMIDJ}}. Indicates high-speed mode is selected for all functions.  
  * *Logic:* High/1 (level sensitive) \= Activate feedback; Low/0 \= Release feedback.  
* **\<SpeedLowLED-F\>:** Activates the SPEED LOW feedback indicator.  
  * *Module Use:* Connected to {{SpeedLowLED-F\>\>C2N-CAMIDJ}}. Indicates low-speed mode is selected for all functions.  
  * *Logic:* High/1 (level sensitive) \= Activate feedback; Low/0 \= Release feedback.  
* **\<fb1\> through \<fb12\>:** Activates the LED feedback for the corresponding general-purpose pushbutton (1-12).  
  * *Module Use:* Connected to {{FB\#\>\>C2N-CAMIDJ}}. Indicates the function (e.g., fb1 \= CAMI 1 selected, fb5 \= Preset 1 selected) is active.  
  * *Logic:* High/1 \= Activate LED; Low/0 \= Release LED.

#### **Digital Outputs (from the C2N-CAMIDJ)**

* **\<IrisAutoBtn\>:** Indicates the IRIS AUTO button is being pressed. The output remains high for as long as the button is pressed.  
  * *Module Use:* Connected to {{C2N-CAMIDJ\>\>IrisAutoBtn}} to activate iris auto mode.  
  * *Logic:* High/1 \= Button pressed; Low/0 \= Button released.  
* **\<IrisManualBtn\>:** Indicates the IRIS MANUAL button is being pressed. Remains high while pressed.  
  * *Module Use:* Connected to {{C2N-CAMIDJ\>\>IrisManualBtn}} to activate iris manual mode.  
  * *Logic:* High/1 \= Button pressed; Low/0 \= Button released.  
* **\<FocusBtn\>:** Indicates the FOCUS button is being pressed. Remains high while pressed.  
  * *Module Use:* Connected to {{C2N-CAMIDJ\>\>FocusBtn}} to activate the encoder wheel's focus function.  
  * *Logic:* High/1 \= Button pressed; Low/0 \= Button released.  
* **\<ZoomBtn\>:** Indicates the ZOOM button is being pressed. Remains high while pressed.  
  * *Module Use:* Connected to {{C2N-CAMIDJ\>\>ZoomBtn}} to allow adjustment of zoom high/low speeds.  
  * *Logic:* High/1 \= Button pressed; Low/0 \= Button released.  
* **\<PanBtn\>:** Indicates the PAN button is being pressed. Remains high while pressed.  
  * *Module Use:* Connected to {{C2N-CAMIDJ\>\>PanBtn}} to allow adjustment of pan high/low speeds.  
  * *Logic:* High/1 \= Button pressed; Low/0 \= Button released.  
* **\<TiltBtn\>:** Indicates the TILT button is being pressed. Remains high while pressed.  
  * *Module Use:* Connected to {{C2N-CAMIDJ\>\>TiltBtn}} to allow adjustment of tilt high/low speeds.  
  * *Logic:* High/1 \= Button pressed; Low/0 \= Button released.  
* **\<JoystickTopBtn\>:** Indicates the HIGH button (top joystick button) is being pressed. Remains high while pressed.  
  * *Module Use:* Connected to {{C2N-CAMIDJ\>\>JoystickTopBtn}} to select high-speed control.  
  * *Logic:* High/1 \= Button pressed; Low/0 \= Button released.  
* **\<JoystickBtmBtn\>:** Indicates the LOW button (bottom joystick button) is being pressed. Remains high while pressed.  
  * *Module Use:* Connected to {{C2N-CAMIDJ\>\>JoystickBtmBtn}} to select low-speed control.  
  * *Logic:* High/1 \= Button pressed; Low/0 \= Button released.  
* **\<WheelClockwise\>:** Indicates the direction of encoder wheel rotation is clockwise. Remains high while rotating.  
  * *Module Use:* Connected to {{C2N-CAMIDJ\>\>WheelClockwise}}.  
  * *Logic:* High/1 \= Rotating clockwise; Low/0 \= Not rotating clockwise.  
* **\<WheelCounterClockwise\>:** Indicates the direction of wheel rotation is counterclockwise. Remains high while rotating.  
  * *Module Use:* Connected to {{C2N-CAMIDJ\>\>WheelCounterClockwise}}.  
  * *Logic:* High/1 \= Rotating counterclockwise; Low/0 \= Not rotating counterclockwise.  
* **\<WheelStopped\>:** Indicates the encoder wheel is stopped. Remains high while not rotating.  
  * *Module Use:* Connected to {{C2N-CAMIDJ\>\>WheelStopped}}.  
  * *Logic:* High/1 \= Wheel stopped; Low/0 \= Wheel rotating.  
* **\<press1\> through \<press12\>:** Indicates the corresponding general-purpose button is being pressed. Remains high while pressed.  
  * *Module Use:* Connected to {{C2N-CAMIDJ\>\>Press\#}} inputs. Triggers functions like press1 \= Select CAMI 1, press5 \= Select Preset 1\.  
  * *Logic:* High/1 \= Button pressed; Low/0 \= Button released.

#### **Analog Inputs (to the C2N-CAMIDJ)**

* **\<Display\>:** Sets the value that will be scaled from 0 to 99 and shown on the 2-digit display (when \<DisplayMode\> is 3d or 4d).  
  * *Module Use:* Connected to the {{Display\>\>C2N-CAMIDJ}} output of the module.  
  * *Value:* 0x0000 (scaled to 00\) to 0xFFFF (scaled to 99).  
* **\<DisplayMode\>:** Selects the content of the 2-digit display.  
  * *Module Use:* Connected to the {{DisplayMode\>\>C2N-CAMIDJ}} output of the module.  
  * *Valid Values:*  
    * 0d (default) \= \--  
    * 1d \= FO (Focus adjust mode)  
    * 2d \= IR (Iris manual adjust mode)  
    * 3d \= 00 to 99 (Displays the scaled value of \<Display\>. Wheel rotation has no effect.)  
    * 4d \= 00 to 99 (Displays scaled value of \<Display\>, then updates the value as wheel rotates.)  
    * 5d \= Turn off 2-digit display.  
    * 6d \= F (Indicates focus adjust mode.)  
    * 7d \= A (Indicates iris manual adjust mode.)  
    * 8d \= FC (Indicates focus adjustment.)  
    * 9d \= AP (Indicates aperture adjustment.)

#### **Analog Outputs (from the C2N-CAMIDJ)**

* **\<Pan\>:** Reports the current pan position (left-right axis) of the joystick.  
  * *Module Use:* Connected to the {{C2N-CAMIDJ\>\>Pan}} input.  
  * *Value:* Ranges from 0xFFFF (full left) to 0x0000 (full right). 0x8000 denotes the center spring-back position.  
* **\<Tilt\>:** Reports the current tilt position (up-down axis) of the joystick.  
  * *Module Use:* Connected to the {{C2N-CAMIDJ\>\>Tilt}} input.  
  * *Value:* Ranges from 0xFFFF (full down) to 0x0000 (full up). 0x8000 denotes the center.  
* **\<Zoom\>:** Reports the current zoom position (twist axis) of the joystick.  
  * *Module Use:* Connected to the {{C2N-CAMIDJ\>\>Zoom}} input.  
  * *Value:* Ranges from 0xFFFF (full twist left) to 0x0000 (full twist right). 0x8000 denotes the center.  
* **\<WheelRate\>:** Reports the speed of rotation and direction of spin of the encoder wheel.  
  * *Module Use:* Connected to the {{C2N-CAMIDJ\>\>WheelRate}} input.  
  * *Value:*  
    * No rotation \= 0x8000  
    * Counterclockwise \= 0x8001 to 0xFFFF (maximum speed)  
    * Clockwise \= 0x7FFF to 0x0000 (maximum speed)  
* **\<SpeedAdjust\>:** Reports the current value of the \<Display\> input, as it is incremented or decremented by the rotation of the encoder wheel (only when \<DisplayMode\> is set to 4d).  
  * *Module Use:* Connected to the {{C2N-CAMIDJ\>\>ScaledDisplayReturn}} input.  
  * *Value:* Ranges from 0xFFFF (full clockwise) to 0x0000 (full counterclockwise).

## **6\. Uploading and Upgrading**

### **Communication Settings**

1. Connect the PC to the control system's COM port using a DB9 male-to-female straight-through cable.  
2. Open Crestron Viewport.  
3. Go to Setup | Communications settings (Alt+D).  
4. Set Connection Type to **RS-232**.  
5. Select the correct COM Port.  
6. Set baud rate (e.g., 115200 for PRO2), Parity: None, Data Bits: Eight, Stop Bits: One.  
7. Ensure XON/XOFF is NOT checked and RTS/CTS IS checked.  
8. Click OK.  
9. Verify communication with Diagnostics | Establish Communications.

### **Uploading a SIMPL Windows Program (.spz)**

1. In Viewport, select File Transfer | Send Program (Alt+P).  
2. Click Browse and select your compiled .spz file.  
3. Check the SIMPL Program box.  
4. Click Send Program.

### **Firmware Upgrade (.upg)**

1. Obtain the latest firmware file (.upg) from the Crestron website.  
2. Establish communication with the control system in Viewport.  
3. Select File Transfer | Update Network Device Firmware.  
4. Select the Net ID of the C2N-CAMIDJ (e.g., OD) and click OK.  
5. Select the firmware .upg file and click Open. The transfer will proceed automatically.

## **7\. Basic Operation**

The example program (C2N-CAMIDJ.ZIP) includes the CamiDJ Interface Module and provides default functionality for the 12 programmable buttons:

* **Buttons 1-4:** Select Camera 1, 2, 3, 4  
* **Buttons 5-11:** Select Preset 1, 2, 3, 4, 5, 6, 7  
* **Button 12:** Preset Speed Adjust

#### **To Set and Recall Presets (using example program):**

1. **Set Recall Speed:**  
   * Press the Preset Speed Adjust button (Button 12).  
   * Use the joystick thumb switches (HIGH/LOW) and the encoder wheel to set the desired high and low speed scaling factors. These settings apply to all presets.  
2. **Save a Preset:**  
   * Select a camera (Button 1-4).  
   * Use the joystick (pan/tilt/zoom) and encoder (focus/iris) to set up the desired target view.  
   * Press and hold a Preset button (Button 5-11) for approximately five seconds. The button's LED will flash to confirm the preset is saved.  
3. **Recall a Preset:**  
   * Select the desired camera.  
   * Select a speed mode (HIGH or LOW).  
   * Momentarily press the desired Preset button (Button 5-11). The camera will move to the preset position. The button's LED will remain on when the position is reached.

## **8\. Problem Solving**

| TROUBLE | POSSIBLE CAUSE(S) | CORRECTIVE ACTION |
| :---- | :---- | :---- |
| Unit does not function. Green **PWR LED** is not illuminated. | Unit is not receiving power, or is receiving insufficient power. | Verify NET port cables are secure. Verify Cresnet power supply is correct and sufficient. |
| Unit does not function. Yellow **NET LED** is not illuminated. | Improper Net ID used. | Verify the C2N-CAMIDJ hardware Net ID matches the Net ID in the SIMPL program. |
|  | Loose connection. | Verify the NET port cable is secure. |

## **9\. Appendix: CamiDJ Interface Module**

The CamiDJ Interface v0.3 module (provided in the example program) simplifies programming. It accepts inputs from the C2N-CAMIDJ symbol and outputs the processed signals to control camera interfaces (like the C2N-CAMIDSPT).  
It handles:

* Selection logic for cameras and presets.  
* Timeout logic for the encoder wheel (reverting to focus).  
* Speed scaling calculations.  
* Ramping for pan, tilt, zoom, and focus.  
* Preset save/recall logic.

Refer to the SIMPL Windows Help file (F1) for detailed signal descriptions of the module.

## **10\. Return and Warranty Policies**

* **Merchandise Returns:** Contact Crestron for an RMA (Return Merchandise Authorization) number before returning any product.  
* **CRESTRON Limited Warranty:**  
  * **3 Years:** Standard warranty for products from manufacturing defects.  
  * **1 Year:** Disk drives, moving/rotating mechanical parts, pan/tilt heads, and power supplies.  
  * **90 Days:** Touchscreen display and overlay components.  
  * **Not Covered:** Batteries and incandescent lamps.  
* This warranty does not cover products with altered serial numbers or those subjected to misuse, modification, or improper installation.
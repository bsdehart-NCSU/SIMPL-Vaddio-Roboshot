# **Crestron SIMPL+ Modules for Vaddio RoboSHOT Cameras**

This repository contains a suite of Crestron SIMPL+ modules for controlling Vaddio RoboSHOT series cameras. These modules offer unified control over both IP (Telnet) and Serial (RS-232) connections and include versions with advanced integration for the Crestron C2N-CAMIDJ joystick controller.

## **Modules Overview**

There are four primary modules available, categorized by their control method and feature set:

1. **Vaddio RoboSHOT Unified Telnet**: Standard IP control for all basic and advanced camera functions.  
2. **Vaddio RoboSHOT Unified RS232 Control**: Standard serial control for all basic and advanced camera functions.  
3. **Vaddio RoboSHOT Unified C2N-CAMIDJ Telnet**: Enhanced IP control with full support for the C2N-CAMIDJ joystick.  
4. **Vaddio RoboSHOT Unified RS232 C2N-CAMIDJ**: Enhanced serial control with full support for the C2N-CAMIDJ joystick.

All modules are designed to be compatible with a wide range of Vaddio RoboSHOT cameras that use the standard Vaddio command set, including the RoboSHOT E, HDBT, HDMI, SDI, and NDI models.  
**Note:** The RoboSHOT 30E-M (Microsoft Teams Version) is **not** compatible as it uses a different control protocol.

## **Key Differences Between Modules**

The main distinctions between the modules lie in the **Control Method** (IP vs. Serial) and the **User Interface Integration** (Standard vs. C2N-CAMIDJ).

### 

### **Control Method: IP (Telnet) vs. Serial (RS-232)**

* **IP/Telnet Modules (Vaddio RoboSHOT Unified Telnet, ...C2N-CAMIDJ Telnet)**  
  * **Connection:** Connects to the camera over an IP network using the Telnet protocol (typically on port 23).  
  * **Requirements:** Requires a TCP/IP Client symbol in your SIMPL program. The camera must have Telnet enabled in its web interface.  
  * **Parameters:** Requires a **Username** and **Password** for login.  
  * **Command Format:** Uses human-readable ASCII commands (e.g., camera pan left 12).  
* **Serial/RS-232 Modules (Vaddio RoboSHOT Unified RS232 Control, ...RS232 C2N-CAMIDJ)**  
  * **Connection:** Connects directly to the camera via an RS-232 serial port.  
  * **Requirements:** Requires a physical COM port on the Crestron processor and proper serial wiring.  
  * **Parameters:** Requires a **Camera ID** (1-7) which must match the physical address set on the camera.  
  * **Command Format:** Uses binary/hexadecimal command packets (e.g., \\x81\\x01\\x06\\x01...).

### 

### **User Interface: Standard vs. C2N-CAMIDJ Integration**

* **Standard Modules (...Unified Telnet, ...Unified RS232 Control)**  
  * **Control:** Designed to be controlled by standard Crestron touch panels, buttons, and analog signals.  
  * **Functionality:** Provides discrete triggers for all camera functions (e.g., Pan\_Left\_trig, Recall\_Preset\_1\_trig) and analog inputs for variable speed control (Pan\_Speed\_ain). This is suitable for GUI-based control systems.  
* **C2N-CAMIDJ Modules (...C2N-CAMIDJ Telnet, ...RS232 C2N-CAMIDJ)**  
  * **Control:** Includes all the functionality of the standard modules but adds extensive logic specifically for the **Crestron C2N-CAMIDJ joystick**.  
  * **Enhanced Functionality:**  
    * **Proportional Joystick Control:** Translates the analog X, Y, and Z axes of the joystick into smooth, variable-speed pan, tilt, and zoom commands.  
    * **Mode-Based Wheel:** The joystick's wheel function changes based on the selected mode (Focus, Iris, Pan Speed, Tilt Speed, Zoom Speed).  
    * **Real-time Feedback:** Provides feedback to the C2N-CAMIDJ's LEDs and 2-digit display, showing the current mode and speed values.  
    * **Persistent Speed Settings:** Operator-adjusted speed settings are saved in non-volatile memory and are retained through reboots.  
  * **Use Case:** Ideal for environments requiring professional, tactile camera operation where an operator uses a physical joystick for precise control.

## 

## **How to Use**

1. **Choose the Right Module:**  
   * For network control from a touch panel: Use Vaddio RoboSHOT Unified Telnet.  
   * For serial control from a touch panel: Use Vaddio RoboSHOT Unified RS232 Control.  
   * For network control with a C2N-CAMIDJ joystick: Use Vaddio RoboSHOT Unified C2N-CAMIDJ Telnet.  
   * For serial control with a C2N-CAMIDJ joystick: Use Vaddio RoboSHOT Unified RS232 C2N-CAMIDJ.  
2. **Add to SIMPL Program:** Import the desired .usp module into your SIMPL Windows project or Userplus folder. It will appear in your User Modules or Project Modules.  
3. **Configure Parameters:**  
   * **For IP Modules:** Set the Username\_param and Password\_param in the module's parameter properties to match the camera's credentials.  
   * **For Serial Modules:** Set the Camera\_ID parameter to match the camera's physical RS-232 address.  
4. **Connect Signals:**  
   * **For IP Modules:** Connect the module's Is\_Connected\_fb, To\_Camera\_tx$, and From\_Camera\_rx$ to a TCP/IP Client symbol configured with the camera's IP address and port 23\.  
   * **For Serial Modules:** Connect the module's RS232\_tx$ and RS232\_rx$ to a COM port on your Crestron processor.  
   * Connect control signals from your touch panel or C2N-CAMIDJ to the corresponding inputs on the module.  
   * Connect feedback outputs from the module to your interface elements to show camera status.  
5. **Consult Help Files:** Each module is linked to a detailed PDF help file that describes every input, output, and parameter. Refer to these for comprehensive integration details.
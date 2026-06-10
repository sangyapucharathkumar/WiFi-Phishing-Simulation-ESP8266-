# 🚀 ESP8266 Captive Portal Demo

An educational project using the **ESP8266 WiFi module** to create a captive portal with DNS spoofing and a simple web interface.  
This project demonstrates how routers and IoT devices can host local web servers, store data in EEPROM, and interact with users via HTML forms.

⚠️ **Disclaimer**: This project is for **educational and demonstration purposes only**.  
Do not use it for malicious activities. Always test in a controlled environment.

---

## ✨ Features
- 📡 Creates a WiFi Access Point (AP) with a custom SSID.  
- 🌐 Redirects all DNS requests to the ESP8266 captive portal.  
- 📝 Displays a styled HTML page simulating router update info.  
- 💾 Stores user input (like test passwords) in EEPROM.  
- 🔄 Allows SSID changes via web form.  
- 🧹 Clear/reset stored data.  
- 💡 LED blink feedback when data is posted.

---

## 🛠 Tech Stack
- **Hardware**: ESP8266 WiFi module  
- **Libraries**:  
  - `ESP8266WiFi.h`  
  - `DNSServer.h`  
  - `ESP8266WebServer.h`  
  - `EEPROM.h`  

---

## 📂 Project Structure

ESP8266-CaptivePortal/
│── CaptivePortal.ino   # Main Arduino sketch
│── README.md           # Project documentation

---

## ⚙️ Setup Instructions
1. Install **Arduino IDE** and add ESP8266 board support.  
2. Connect your ESP8266 board via USB.  
3. Open `CaptivePortal.ino` in Arduino IDE.  
4. Install required libraries via **Library Manager**.  
5. Upload the sketch to your ESP8266.  
6. Connect to the WiFi SSID (default: `Demo WiFi`).  
7. Open any webpage → you’ll be redirected to the captive portal.

---

## 📸 Demo Screenshots
(Add screenshots of your portal page here once tested.)

---

## 📜 License
This project is licensed under the **MIT License**.  
Feel free to use, modify, and share — but always responsibly.

---

## 👨‍💻 Author
**Cherry**  
Android & IoT Developer | GATE CS Aspirant | Tech Explorer  

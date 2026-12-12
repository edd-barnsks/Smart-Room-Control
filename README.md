<img width="650" height="128" alt="image" src="https://github.com/user-attachments/assets/fc6c7134-8a72-410c-93ec-fba38ed23ada" />


<img width="1000" height="142" alt="image" src="https://github.com/user-attachments/assets/2425f92a-d748-46cd-8c45-d649d1152f0c" />


The Smart Room Controller uses an ESP32, a PIR motion sensor, and an LDR light sensor to automatically control room lighting based on movement and environmental brightness. It also features a web dashboard hosted directly on the ESP32, allowing users to monitor and control the system without requiring a separate web server.


**Features**


Automatic lighting based on motion and room brightness.


Manual light control through the web dashboard.


Automatic and Manual operating modes.


Real-time sensor and lighting status monitoring.


Configurable auto-off timer (5–600 seconds).


Default vacancy timeout of 10 seconds.


Activity logging.


Persistent timer settings using ESP32 Preferences.


Automatic Wi-Fi reconnection.


Responsive, ESP32-hosted web interface.


Automatic lighting continues to operate even without a Wi-Fi connection.


**Technologies Used**

ESP32


Arduino C++


Arduino IDE


TypeScript


JavaScript


HTML and CSS


Node.js


HTTP REST API


ESP32 Preferences (NVS)


Wi-Fi


**Project Status**


The final prototype is fully assembled and functional. The sensors, LED, ESP32 firmware, and web dashboard have been integrated and prepared for the final project presentation and demonstration.

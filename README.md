# esp8266-SECURITY-X
Tools for Wi-Fi network penetration testing (use only on your own network or on networks for which you have written permission to use such tools)

🔌 Pin Mapping (default)
Fungsi	    GPIO     	NodeMCU
OLED SDA    	4     	D2
OLED SCL    	5     	D1
LED         	2	      D4 (built-in)
BTN UP      	12    	D6
BTN DOWN    	13	    D7
BTN LEFT	    14	    D5
BTN RIGHT	    0     	D3
BTN OK	      15	    D8 (pin D8 is in parallel with a 10K resistor to GND, and the other button pin is connected to 3.3V)

🙏 Acknowledgments
This project would not exist without the work and research of the incredible developers in the WiFi security community:

- Spacehuhn — creator of the ESP8266 Deauther, a pioneer in deauther firmware that inspired many similar projects

- m1z / m1zer — contributor to research on deauth and promiscuous mode on the ESP8266

- The ESP8266 Arduino Core developers — for supporting `wifi_send_pkt_freedom`, `wifi_set_promiscuous_rx_cb`, and low-level radio APIs

- Contributors to lwIP2 & NAPT — for the NAT implementation on the ESP8266 that enables "Xtender" mode

- Adafruit — for the SSD1306 & GFX libraries

- The GitHub community — everyone who has shared code, reported issues, and provided solutions

** "Standing on the shoulders of giants" — this project is the result of learning from the community's documentation and open-source code. Respect to all the original contributors.

📜 License & Ethics
- The code is provided for research and educational purposes.

- Do not use it to disrupt networks without authorization.

- Do not use it for any illegal activities.

- Deauth and "Evil Twin" attacks may be unlawful in many jurisdictions.

- Users are solely responsible for their own actions.

Pengguna bertanggung jawab penuh atas tindakannya

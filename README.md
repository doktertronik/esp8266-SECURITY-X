# esp8266-SECURITY-X  
Tools for Wi-Fi network penetration testing (use only on your own network or on networks for which you have written permission to use such tools)  
WIRING DIAGRAM  
<img width="1062" height="738" alt="wiring" src="https://github.com/user-attachments/assets/3b50828d-4337-48d4-a81f-65096791bb2d" />  
  
🔌 Pin Mapping (default):   
| OLED | SDA | GPIO4 - D2 | 
| :--- | :---: | ---: |
| OLED | SCL | GPIO5 - D1 |  
| LED | GPIO2 | D4 (built-in) |  
| BTN UP | GPIO12 | D6 |  
| BTN DOWN | GPIO13 | D7 |  
| BTN LEFT | GPIO14 | D5 |  
| BTN RIGHT | GPIO0 | D3 |  
| BTN OK | GPIO15 | D8 (pin D8 is in parallel with a 10K resistor to GND, and the other button pin is connected to 3.3V) |      

  
 DEFAULT LOGIN :  
| Username | doktertronik |
| :--- | ---: |
| Password | security123 |       

   
IMAGE : 
  
<img width="4160" height="3120" alt="IMG" src="https://github.com/user-attachments/assets/f203fb83-de65-40a2-b696-fc5962ae0d91" />  
  
SCREENSHOT :  
  
<img width="720" height="1600" alt="Screenshot_1" src="https://github.com/user-attachments/assets/caf1318e-dfb7-4bf7-b914-a6407239851f" />    
<img width="720" height="1600" alt="Screenshot_2" src="https://github.com/user-attachments/assets/bae941d7-379c-4f78-84aa-a0d1a335b103" />    
<img width="720" height="1600" alt="Screenshot_3" src="https://github.com/user-attachments/assets/77d9e97e-45f8-42c5-b286-a71183242a24" />    
<img width="720" height="1600" alt="Screenshot_4" src="https://github.com/user-attachments/assets/e046279f-5bea-4538-864b-42d98cbd347c" />    



  
 
🙏 Acknowledgments
This project would not exist without the work and research of the incredible developers in the WiFi security community:

- Spacehuhn — creator of the ESP8266 Deauther, a pioneer in deauther firmware that inspired many similar projects

- m1z / m1zer — contributor to research on deauth and promiscuous mode on the ESP8266

- The ESP8266 Arduino Core developers — for supporting `wifi_send_pkt_freedom`, `wifi_set_promiscuous_rx_cb`, and low-level radio APIs

- Contributors to lwIP2 & NAPT — for the NAT implementation on the ESP8266 that enables "Xtender" mode

- The GitHub community — everyone who has shared code, reported issues, and provided solutions  

** "Standing on the shoulders of giants" — this project is the result of learning from the community's documentation and open-source code. Respect to all the original contributors.    

📜 LICENSE & ETHICS   
- The code is provided for research and educational purposes.

- Do not use it to disrupt networks without authorization.

- Do not use it for any illegal activities.

- Deauth and "Evil Twin" attacks may be unlawful in many jurisdictions.

- Users are solely responsible for their own actions.

  
https://t.me/@dokter_tronik

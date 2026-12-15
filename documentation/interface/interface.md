# Interface

### Kundenschnittstelle
| Interface           | Funktion                           | Info |
|---------------------|------------------------------------|------|
| X6                  | TCP/IP zum Kunden                  | - Port 502 Modbus TCP  <br> - Port 443 Https Webvisu Html 5 |
| X9 USB1             | RS485 zum Kunden                   | Modbus RTU COM3 |
| X9 USB2             | RS485 zum Kunden                   | Modbus RTU COM4 |

### Interne schnittstellen
| Interface           | Funktion                           | Info |
|---------------------|------------------------------------|------|
| X5                  | TCP/IP                             | Tech Netz CTA |
| X2                  | RS485 zu Frequenzumrichter         | Modbus RTU COM1 |
| X8                  | RS485 zu Modbus feldgeräten        | Modbus RTU COM2 |

### Topologie Schema
<img width="945" height="581" alt="image" src="https://github.com/user-attachments/assets/c13b4fa2-855d-4305-99b0-1785181e9226" />

### Netzwerkadressen
| Gerät               | Interface           | IP            | Subnetz       | Gateway  |
|---------------------|---------------------|---------------|---------------|----------|
| HOOC                |X2                   | 10.0.1.1      | 255.255.255.0 | 10.0.1.1 |
| Kontron Cp6x        |X5                   | 10.0.1.12     | 255.255.255.0 | 10.0.1.1 |
| WAGO FC750-362      |X1                   | 10.0.1.13     | 255.255.255.0 | 10.0.1.1 |

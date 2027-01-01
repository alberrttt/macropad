# Macropad

## Firmware
I've included the QMK configuration files for my macropad in `./firmware`. 

## Description

My project is an 10 key + 1 rotary encoder macropad.

I chose a macropad because my daily driver is a 60% keyboard, and so I don't have function keys (F1,F2, etc), and I don't have a DELETE button either. Thus a macropad with function keys would be very conveinent for me. I also wanted to do a simple project, as this is my very FIRST electronics project! Hurray!

I've included the .uf2 file for the firmware in ./firmware.

In ./cad, `macropad` files contain the whole project, with the electronics models as well.
`Case.step` and `Plate.step` are what I've actually made.


### Schematic:
![image](https://cdn.hackclub.com/01a2cf01-8414-774e-b6d8-735a20e17d6f/paste-1798769316072.png)

### PCB:
![image](https://cdn.hackclub.com/01a2cf01-e4d9-7907-9c4f-a6902f83ae2b/paste-1798769340953.png)

### 3D model:
![image](https://cdn.hackclub.com/01a2cf08-ab42-76ba-b303-a2f91bd51375/paste-1798769784424.png)


### BOM
| Part | Type | Quantity | Unit price (USD) | Line total (USD) | Link | Vendor | Funding | Notes | Footprint |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Diodes | Part | 11 | 0.24 | 2.64 | https://www.aliexpress.us/item/3256811580628264.html?channel=twinner | | Grant | | Diode_THT:D_DO-35_SOD27_P7.62mm_Horizontal |
| Gateron Milky Yellow | Part | 10 | 1.30 | 13.00 | https://a.co/d/08n32iOz | | Grant | | Button_Switch_Keyboard:SW_Cherry_MX_1.00u_PCB |
| Rotary Encoder | Part | 1 | 3.09 | 3.09 | https://www.aliexpress.us/item/3256805796819763.html | | Grant | | Rotary_Encoder:RotaryEncoder_Alps_EC11E-Switch_Vertical_H20mm |
| Seeeduino Xiao RP2040 | Part | 1 | 9.99 | 9.99 | https://a.co/d/00zWuwmO | | Grant | | footprints:XIAO-Generic-Hybrid-14P-2.54-21X17.8MM |
| Keycaps | Part | 10 | 0.29 | 2.90 | https://www.aliexpress.us/item/3256810533781399.html | | Grant | | |
| Rotary Encoder Plum | Part | 1 | 1.80 | 1.80 | https://www.aliexpress.us/item/3256805796819763.html | | Grant | | |
| PCB | PCB | 1 | 2.00 | 2.00 | | | Grant | | |
| Amazon Taxes | Tax or fee | | 2.01 | 2.01 | | | Grant | Amazon Taxes | |
| JLCPCB Shipping | Shipping | | 7.96 | 7.96 | | | Grant | JLCPCB Shipping | |
| ALIExpress Shipping+Other Fees | Shipping | | 2.98 | 2.98 | | | Grant | ALIExpress Shipping+Other Fees | |
| Total | | | | 48.37 | | | | | |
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
| Qty | Name | Footprint | Price (USD) | Link |
| --- | --- | --- | --- | --- |
| 11 | Diodes | Diode_THT:D_DO-35_SOD27_P7.62mm_Horizontal | 2.69 | https://www.aliexpress.us/item/3256811580628264.html?channel=twinner |
| 10 | Gateron Milky Yellow | Button_Switch_Keyboard:SW_Cherry_MX_1.00u_PCB | 12.99 | https://a.co/d/08n32iOz |
| 1 | Rotary Encoder | Rotary_Encoder:RotaryEncoder_Alps_EC11E-Switch_Vertical_H20mm | 3.09 | https://www.aliexpress.us/item/3256805796819763.html |
| 1 | Seeeduino Xiao RP2040 | footprints:XIAO-Generic-Hybrid-14P-2.54-21X17.8MM | 9.99 | https://a.co/d/00zWuwmO |
| 10 | Keycaps | | 2.85 | https://www.aliexpress.us/item/3256810533781399.html |
| 1 | Rotary Encoder Plum | | 1.8 | https://www.aliexpress.us/item/3256805796819763.html |
| 1 | PCB | | 2 | |
| | | | 2.01 | Amazon Taxes |
| | | | 7.96 | JLCPCB Shipping |
| | | | 2.98 | ALIExpress Shipping+Other Fees |
| | | | 48.36 | Total |
# NFC Keychain & Business Card PCB
[FINAL IMAGES](Images/MAin.png)
[FINAL IMAGES](Images/MAIN1.png)
[FINAL IMAGES](Images/MAIN2.png)

A battery-free, glow-up My personal NFC card  designed in KiCad. When you tap  to any NFC-enabled smartphone, the led will glow and you can porgram it to open your website or u can store small things like contact number and etc. 


## Features
1  - Its the standard Credit Card size and also have one 4mm hole to use it keychain 
2 - It have one red Glow up led in between which will glow when u tap to the NFC enabled smartphone 
3 - It work on the 13.5 Mhz frequency to take energy via NFC 

## Schematics

I make the schematics in the Kicad Usinf in built symbol like NT3H2111W0FT1X , R_small , C_samll and for the antenna I  used the Antenna loop and assign with the custom made Antenna which I design myself

[FINAL IMAGES](Images/Schematics.png)

## PCB Specifications

| **Dimensions**  `85.60 × 54.00 mm` 
| **Board Thickness** recommend to 1.0 mm 
| **Solder Mask**  Matte Black
| **Silkscreen**  White  
| **Keychain Hole** | Optional `4–5 mm` cutout in a copper-free corner (keep clear of the NFC coil) |

[FINAL IMAGES](Images/PCb1.png)
[FINAL IMAGES](Images/PCb2.png)
[FINAL IMAGES](Images/PCb3.png)

## NFC Antenna Footprint (`NFC_Coil_48x25mm`)

* **Type:** Custom KiCad Net-Tie footprint paired with `Antenna_Loop` symbol
* **Outer Size:** 48 mm x 25 mm
* **Turns:** 5-turn planar spiral 
* **Trace / Gap / Pitch:** 0.35m trace width 


## Silkscreen Artwork & KiCad Import
it is generated using Ai and converted from the KICad Application into the silkscreen. 

## AI Usage 
I used Ai to generate the custom silkscreen and the rest of the work is done by me and 

## Bill of Materials (BOM)

| Ref | Qty | MOQ | Unit Price (INR) | Unit Price (USD) | MOQ Total (USD) | Vendor |
| --- | :---: | :---: | :---: | :---: | :---: | --- |
| `U1` | 1 | 1 | ₹180.00 | \$1.92 | \$1.92 | [DigiKey](https://www.digikey.in/en/products/detail/nxp-usa-inc/NT3H2111W0FT1X/5872981) |
| `D1` | 1 | 30 | ₹0.58 | \$0.0062 | \$0.19 | [Ktron](https://www.ktron.in/product/smd-red-led-0805/) |
| `R1` | 1 | 40 | ₹0.28 | \$0.0030 | \$0.12 | [Ktron](https://www.ktron.in/product/resistor-220-ohms-5-1-8w-smd-0805/) |
| `C1` | 1 | 15 | ₹1.15 | \$0.0123 | \$0.18 | [Ktron](https://www.ktron.in/product/100nf-50v-ceramic-capacitor-smd-0805/) |
| `C2` | 1 | 20 | ₹1.02 | \$0.0109 | \$0.22 | [Ktron](https://www.ktron.in/product/22pf-50v-multi-layered-ceramic-capacitor-mlcc/) |
| `PCB` | 1 | 5 | ₹180.00 | \$1.92 | \$9.61 | [Robu](https://robu.in/product/online-pcb-manufacturing-service/) |
| `Carabiner` | 1 | 1 | ₹190.00 | \$2.03 | \$2.03 | [Amazon](https://www.amazon.in/RIANZ-Aluminum-Carabiner-Keychain-Locking/dp/B07JHP12KH/ref=sr_1_8?crid=3SHUG49XVDDHK&dib=eyJ2IjoiMSJ9.yeHzXDhnu8g5_3n9axas-aIcYz70i2IP-yPAX-ode0NHpAxSnfpCEZGwo0GROQ__q8IF9sJO64Hjm9ox4FYWr2jfIesK10vL2PdtdMU0MGFkLvBMqrJlbniQvzOu1LItbiNsUU5f72qFz-C1yK_KL3SSnTRjfcJIFAfDCSP95tLidmr6IgyVFA9kYtJb4DL4Fkl-Y2GEWt_5ugMtmbjBXYzHKGhlSK5stxw8FI5-Kb9HF7nbENT4x4tipw4QP3KUVOCA1F1CuAaQm6qXfmoTzow2hMrPZSJ6Ze4lSrQdwTU.Z-0nVsAp4mmyymXvZjWOPrAdEPrJ4twt3jgDxiIKV2w&dib_tag=se&keywords=carabiner&qid=1798566543&sprefix=carabin%2Caps%2C299&sr=8-8) |
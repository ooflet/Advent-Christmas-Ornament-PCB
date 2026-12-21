# 555 LED Chaser - Christmas Ornament


<img width="292" height="404" alt="image" src="https://github.com/user-attachments/assets/330b0e98-cf20-48c4-894b-4fa808dc7ece" />
<img width="292" height="404" alt="image" src="https://github.com/user-attachments/assets/a75df871-dcf9-4566-85c1-3c5e923676ed" />

*components arent shown because i dont have the real estate to bomb my pc with a multi-gb download, sorry!*

# Description
This is a 555 LED Chaser that flashes 10 LEDs in a sequence, in the shape of a neat Christmas tree suitable to hang on a Christmas tree (how meta!!). It uses a TI CD4017BE IC to drive the LEDs and is fully made in KiCAD.

# Schematic View
<img width="493" height="752" alt="image" src="https://github.com/user-attachments/assets/99ed4780-bab2-4543-9bff-228eec780adb" />

# Bill of Materials
| Ref | Qty | Value | Part / Description | Footprint |
|---|---|---|---|---|
| C1 | 1 | 0.01 µF | Radial electrolytic/polar cap | CP_Radial_D5.0mm_P2.00mm |
| C2 | 1 | 1 µF | Disc/ceramic capacitor | C_Disc_D7.5mm_W2.5mm_P5.00mm |
| D1–D10 | 10 | LED | 3 mm LED, through-hole | LED_D3.0mm |
| J1 | 1 | Conn_01x02 | 2-pin 2.54 mm header | PinHeader_1x02_P2.54mm_Vertical |
| R1 | 1 | 1 kΩ | Resistor, axial, 1/4 W | R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm |
| R2 | 1 | 470 Ω | Resistor, axial, 1/4 W | R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm |
| RV1 | 1 | 50 kΩ | Potentiometer, Vishay T93YA, vertical trimmer | Potentiometer_Vishay_T93YA_Vertical |
| U1 | 1 | NE555P | 555 timer, DIP-8 | DIP-8_W7.62mm |
| U2 | 1 | CD4017BE | Decade counter/divider, DIP-16 | DIP-16_W7.62mm |

# Pricing
| Part | Qty | Supplier | Price (AUD) |
|---|---|---|---|
| CD4017BE (DIP-16) | 1 | DigiKey AU | $2.07 |
| NE555P (DIP-8) | 1 | DigiKey AU | $0.81 |
| 3 mm red LED (ZD0104) | 10 | Jaycar | $7.50 ($0.75 each at 10+) |
| 50 kΩ Vishay T93YA trimmer (T93YA503KT20) | 1 | Element14 AU | $4.65 |
| 1 kΩ resistor (RR0572, pack of 8) | 1 | Jaycar | ~$0.85 |
| 470 Ω resistor (pack of 8) | 1 | Jaycar | ~$0.85 |
| 10 nF capacitor (RM7065) | 1 | Jaycar | $0.35 |
| 1 µF electrolytic capacitor (RE6032) | 1 | Jaycar | $0.30 |
| PCB | 5 | JLCPCB | $3.08 |
| **Total** | | | **~$22** |

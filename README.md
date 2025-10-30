# 🔢 Arduino UNO 7-Segment Display Counter

This project demonstrates how to display digits **0–9** on a **7-segment display** using an **Arduino UNO**.  
It cycles through each number with a 1-second delay between them — a simple yet powerful example of bitwise operations and digital control in embedded systems.

---

## 🧠 Overview

A **7-segment display** consists of seven LEDs (segments **a–g**) and sometimes a **dot (h)**.  
By turning ON and OFF different combinations of these LEDs, we can display numbers and some characters.

This project uses **bit masking** to control each segment individually.

---

## ⚙️ Hardware Requirements

- Arduino UNO  
- 7-Segment Display (Common Cathode or Common Anode)  
- 220Ω resistors (one per segment)  
- Jumper wires  
- Breadboard  

---

## 🔌 Circuit Connection

| Segment | Arduino Pin |
|----------|--------------|
| a | 3 |
| b | 4 |
| c | 5 |
| d | 6 |
| e | 7 |
| f | 8 |
| g | 9 |
| h (dot) | 10 |
| Common | 11 |

⚠️ Connect pin **11** to **GND** for Common Cathode or **VCC** for Common Anode (depending on display type).  
You may need to invert the logic (HIGH/LOW) depending on your module type.

---

## 🧾 Arduino Code

```cpp
const int a = 3;
const int b = 4;
const int c = 5;
const int d = 6;
const int e = 7;
const int f = 8;
const int g = 9;
const int h = 10;
const int _7seg = 11;

void Printdata(unsigned char data)
{
  if (data & 0x01 == 0x01) digitalWrite(a, HIGH); else digitalWrite(a, LOW);
  if (data & 0x02 == 0x02) digitalWrite(b, HIGH); else digitalWrite(b, LOW);
  if (data & 0x04 == 0x04) digitalWrite(c, HIGH); else digitalWrite(c, LOW);
  if (data & 0x08 == 0x08) digitalWrite(d, HIGH); else digitalWrite(d, LOW);
  if (data & 0x10 == 0x10) digitalWrite(e, HIGH); else digitalWrite(e, LOW);
  if (data & 0x20 == 0x20) digitalWrite(f, HIGH); else digitalWrite(f, LOW);
  if (data & 0x40 == 0x40) digitalWrite(g, HIGH); else digitalWrite(g, LOW);
  if (data & 0x80 == 0x80) digitalWrite(h, HIGH); else digitalWrite(h, LOW);
}

unsigned char i, segment[10] = {
  0x0C, 0xF9, 0xA4, 0xB0, 0x99,
  0x92, 0x82, 0xF8, 0x80, 0x90
};

void setup()
{
  pinMode(a, OUTPUT);
  pinMode(b, OUTPUT);
  pinMode(c, OUTPUT);
  pinMode(d, OUTPUT);
  pinMode(e, OUTPUT);
  pinMode(f, OUTPUT);
  pinMode(g, OUTPUT);
  pinMode(h, OUTPUT);
  pinMode(_7seg, OUTPUT);
}

void loop()
{
  for (i = 0; i < 10; i++) {
    Printdata(segment[i]);
    digitalWrite(_7seg, HIGH);
    delay(1000);
  }
}
🚀 How to Upload
Open Arduino IDE

Paste the code above

Select Board → Arduino UNO

Select your COM Port

Click Upload

Your display will count from 0 to 9, showing each digit for one second.

🧰 Tools Used
Arduino IDE (version 2.0 or higher)

GitHub Desktop (optional, for version control)

📸 Output
🔹 The display counts from 0 → 9 repeatedly
🔹 Each number appears for 1 second
🔁 Continuous loop

# Carte Meteo Lora 2

Lora -> 2.4GHz, 5GHz Wi-Fi and 802.15.4 gateway with oled display

## IC List

- ESP32-C5HF4 (MCU)
- LDL212 (+3V3 LDO)
- SX1262TR8 (SX1262 LoRa module)
- HS96L03W2C03 (OLED display)
- WS2812B (Addressable RGB LED)

## Top preview

<img width="1165" height="909" alt="image" src="https://github.com/user-attachments/assets/f9e8d613-0003-418a-9dd1-ce932e88a5c7" />

## Preview 3d render

<img width="985" height="874" alt="image" src="https://github.com/user-attachments/assets/53ebc46d-2c6f-42ac-875d-2b3774b1c9a9" />

## Pictures

## Pin definitions

```c
#define LORA_RST_PIN 24
#define LORA_DIO1_PIN 25
#define LORA_BUSY_PIN 27
#define LORA_DIO3_PIN 26
#define LORA_CS_PIN 3
#define LORA_SCK_PIN 2
#define LORA_MISO_PIN 4
#define LORA_MOSI 5

#define SCL_PIN 6
#define SDA_PIN 7

#define RGB_PIN 23
```

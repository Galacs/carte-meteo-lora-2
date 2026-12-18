# Carte Meteo Lora 2

*2026-05-25 - 2026-05-30*

Lora -> 2.4GHz, 5GHz Wi-Fi and 802.15.4 gateway with oled display

## IC List

- ESP32-C5HF4 (MCU)
- LDL212 (+3V3 LDO)
- SX1262TR8 (SX1262 LoRa module)
- HS96L03W2C03 (OLED display)
- WS2812B (Addressable RGB LED)

## Related repositories

- [Galacs/weather-server-stack](https://github.com/Galacs/weather-server-stack) (weather server)
- [Galacs/weather-client-arduino](https://github.com/Galacs/weather-client-arduino) (weather station firmware)

## Top preview

![Board top preview](docs/preview_top.png)

## Preview 3d render

![Board 3D preview](docs/preview_iso.png)

![Board bottom preview](docs/preview_bottom.png)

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

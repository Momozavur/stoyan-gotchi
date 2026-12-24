# Stoyan Gotchi – a two-button virtual pet

<img src="images/stoyan-gotchi.webp" alt="Stoyan Gotchi running on a LILYGO T-Display S3" width="420" />

Stoyan lives on a LILYGO T-Display S3. One button cycles through the menu and the other selects an action.

**→ [Watch the project video (in Bulgarian)](https://www.instagram.com/p/DciuIP5K_Wu/)**

## What's Inside

| Component | Part |
| --- | --- |
| Board | LILYGO T-Display S3 |
| Screen | 170 × 320 pixels in portrait orientation |
| Graphics | TFT_eSPI |
| Saved state | ESP32 Preferences |

## Getting Started

1. Open [stoyan.ino](stoyan/stoyan.ino) in the Arduino IDE with the ESP32 board package installed.
2. Install TFT_eSPI and select `Setup206_LilyGo_T_Display_S3.h` in `User_Setup_Select.h`. The sketch header includes the manual ST7789 pin mapping.
3. Select the T-Display S3 and upload the sketch.

## Controls

| Button | Action |
| --- | --- |
| GPIO 0 | Move to the next option |
| GPIO 14 | Select or perform an action |

## License

This project is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0).

The game code uses the [MIT License](stoyan/LICENSE).

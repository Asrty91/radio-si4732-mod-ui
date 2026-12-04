This project is limited to modifying the display and Wi-Fi from the original source "SI4735_2.8_TFT_SI5351_V.5.2b_Dark.zip." Of course, I've also asked permission to modify the original file from IU4ALH.
https://github.com/IU4ALH/IU4ALH/tree/main

I've added several themes and settings to this v6.0 project. This file can run on two types of 2.8-inch screens: ST7789 & ILI9341.

- If you want the waterfall and WiFi audio remote to work, you'll need an LM386 IC or one transistor for audio amplification to the GPIO32.
- It can also work without the DS1307, as the clock can be adjusted after connecting to Wi-Fi.
- You can use one or two rotary tuners, as the additional rotary is only for adjusting the volume, BFO, and mute.
- I've also provided more settings for the SI5351 module if you use this module. However, the radio will also work if you use it. Using XTAL 32.768, the SI5351 feature automatically doesn't work.

I've provided two programs: INO and BIN. Those who want to install can choose one. Using INO is a bit complicated, requiring changes to the TFT ESPI library. Using the BIN file is easier; just install it, and I've also provided the flash tool in the file.

The LM368 schematic is the same as usual. If you only want to use one transistor, I'll also provide the schematic later.

That concludes my explanation. I've also listed the features in the folder notes or installation guide at the bottom of the page.

If there are any shortcomings, please understand. I'm still new to the radio world, as my initial goal was only to modify the appearance.

Thank you.

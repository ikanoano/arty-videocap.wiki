## How much of frequency does clk_wiz_1 inputs?
Assuming 720p, it should be around 70MHz.

## An error related to "CLOCK_DEDICATED_ROUTE" occurred while vivado implementation step.
Please check that clk_wiz_0 is PLL, and others are MMCM.

## What means do LEDs have?

| LED name | mean |
----|---- 
| LD0 | Blue channel bonded |
| LD1 | Green channel bonded |
| LD2 | Red channel bonded |
| LD3 | Bitstlip done |
| LD4 | Deserializer clock locked |
| LD5 | All channel bonded |
| LD6 | Video capture enable |
| LD7 | Vsync detect inverted |

## What means do Toggle switches have?
| LED name | mean |
----|---- 
| SW0 | Enable video capture |
| SW1 | Invert vsync detect |

## My NIC seems to ignore the streaming packet.
Arty-hdmicap adopts jumboframes.
Some NIC ignore them by default even they know jumboframes.
Please check the configuration.

## Why long HDMI cable is recommended?
I am new to high-frequency things, but it seems a long cable somehow absorbs signal reflection.
I could capture the video using 3m cable, but was very unstable when using shorter one.


Special thanks to [kamiyaowl](https://github.com/kamiyaowl/).
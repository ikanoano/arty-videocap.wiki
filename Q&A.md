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

## ffplay says "Picture size 30x0 is invalid"
I confirmed there is a case that arty-videocap considers audio content as video one.
If you use Nintendo switch, to remove audio content from the signal, insert an audio plug to your console and reboot it.

Special thanks to [kamiyaowl](https://github.com/kamiyaowl/) and [taniho0707](https://github.com/taniho0707)
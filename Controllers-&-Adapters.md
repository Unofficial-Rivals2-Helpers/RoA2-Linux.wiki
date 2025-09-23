This page will detail Linux Compatibility with Certain Controllers / Adapters:

## Controllers tested on Linux System:
- 8Bitdo Ultimate 2 2.4 Ghz
- 8Bitdo Ultimate 2.4 Ghz
- Xbox 360 Controller
- Nintendo Pro Controller*
- GC Ultimate (XInput)

* The Nintendo Pro Controller requires Steam Input to be enabled.

## Adapters tested on Linux System with RoA2 Compatibility:
- Mayflash (Set in PC Mode)
- Input Integrity (Set in XInput Mode)

Is is important to note that when the controllers are put into XInput mode, the buttons will show up as Xbox buttons rather than GCC buttons. The different "mapping" of the buttons (Mapping is in quotations because the buttons are not the concern to my knowledge); however, should not affect performing moves (specials, normal attack, jump, shield, etc.)

## Controller input latency
If one is not using a nintendo pro controller, disabling steam input will remove that input latency.

## Why do i need to set my adapter to XInput/PC Mode for my GCC? 
RoA2 does not have built-in libusb support and as a result, adapters will not detect GCC in WiiU Mode. Windows has it's generic USB drivers that only does work on windows; therefore, requiring XInput to be used.

That being said, there has been talks about stick sensitivities/deadzones not being the same between Linux & Windows; however, I (Wk-Kz) have not seen any legitimate proof of that and only talks. I may be completely incorrect on this; however, there has been no proper testing (to my knowledge) that shows that there is a huge difference between the two.

Aether Studios is aware of this and has stated publicly during a dev stream that they are working towards providing a solution via SDL.

Source: https://www.youtube.com/watch?t=4353&v=gsZEsk2z-n8&feature=youtu.be

### Stick Sensitivities/Deadzones
In the case that there is proof that stick sensitivities/deadzones are different, this section will be reserved and can be populated by anyone.
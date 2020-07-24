# RX72N Envision Kit RTOS Demo programs

When you want information of the RX72N Envision KIT, please look at the following pages.<br>
<br>
[https://github.com/renesas/rx72n-envision-kit/wiki/home](https://github.com/renesas/rx72n-envision-kit/wiki/home) (English)<br>
[https://github.com/renesas/rx72n-envision-kit/wiki/ホーム](https://github.com/renesas/rx72n-envision-kit/wiki/%E3%83%9B%E3%83%BC%E3%83%A0)  (Japanese)<br>

## Build environment

e2 studio v2020-07 (not including compiler)<br>
\+ GNURX 2020 q2 (8.3.0.202002)<br>
\+ CC-RX V3.02.00<br>
\+ ICCRX V4.14.1.5408<br>
CS+ V8.04.00 (including CC-RX V3.02.00)<br>
EWRX V4.14.1 (including ICCRX V4.14.1.5408)<br>

## Code generator and additional files (These are necessary to re-generate code.)

RX SmartConfigurator (e2 studio plugin version) V2.6.0 (included in e2 studio)<br>
RX SmartConfigurator (standalone version) V2.6.0<br>
RX Driver Package V1.26<br>
RX FreeRTOS Package V10.0.3(Rev.1.03)<br>

## Download pages

e2 studio 2020-07 --> [https://www.renesas.com/products/software-tools/tools/ide/e2studio.html#downloads](https://www.renesas.com/products/software-tools/tools/ide/e2studio.html#downloads)<br>
CS+ V8.04.00 --> [https://www.renesas.com/products/software-tools/tools/ide/csplus.html#downloads](https://www.renesas.com/products/software-tools/tools/ide/csplus.html#downloads)<br>
EWRX V4.14.1 --> [https://www.iar.com/iar-embedded-workbench/#!?architecture=RX](https://www.iar.com/iar-embedded-workbench/#!?architecture=RX) (The Kickstart, 64K size-limited version is OK.)<br>
GNURX 2020 q2 (8.3.0.202002) --> [https://gcc-renesas.com/rx-download-toolchains/](https://gcc-renesas.com/rx-download-toolchains/)<br>
RX SmartConfigurator V2.6.0 --> [https://www.renesas.com/products/software-tools/tools/solution-toolkit/smart-configurator.html#downloads](https://www.renesas.com/products/software-tools/tools/solution-toolkit/smart-configurator.html#downloads)<br>
RX Driver Package V1.26 --> [https://www.renesas.com/products/software-tools/software-os-middleware-driver/software-package/rx-driver-package.html#downloads](https://www.renesas.com/products/software-tools/software-os-middleware-driver/software-package/rx-driver-package.html#downloads)<br>
RX FreeRTOS Package V10.0.3(Rev.1.03) --> [https://www.renesas.com/products/software-tools/software-os-middleware-driver/software-package/rx-family-renesas-freertos.html#sampleCodes](https://www.renesas.com/products/software-tools/software-os-middleware-driver/software-package/rx-family-renesas-freertos.html#sampleCodes)<br>

## Install folders (as an example)

e2 studio 2020-07 --> C:\Renesas\e2studio64<br>
CS+ V8.04.00 --> C:\Renesas<br>
EWRX V4.14.1 --> C:\Renesas\EWB\8.4<br>
RX SmartConfigurator --> C:\Renesas<br>

## How to build and run the RTOS Demo program

Connect an USB cable between the RX72N Envision KIT's ECN1 USB connector and PC' USB port to enable debugging.

### e2 studio & GNURX/CC-RX/ICCRX

Do the following steps as you usually do (or as the RX72N Envision KIT's wiki describes it).

(1) Import the project.<br>
(2) Build it.<br>
(3) Debug it to run it.<br>

### CS+ & CC-RX

Do the following steps.

(1) Open the project file 'Demo/RX700_RX72N_EnvisionKit_Renesas_e2studio_CS+/RTOSDemo.mtpj'.<br>
(2) Build it.<br>
(3) Debug it to run it.<br>

Screen snap shots are as followings:

!!! TODO !!!

### EWRX & ICCRX

Do the following steps.

(1) Open the workspace file 'Demo/RX700_RX72N_EnvisionKit_IAR_e2studio_EWRX/RTOSDemo.eww'.<br>
(2) Build it.<br>
(3) Debug it to run it.<br>

Screen snap shots are as followings:

!!! TODO !!!

## How to test the RTOS Demo program

### Simple blinky demo

* Check the following LED blinks with 0.2sec interval.

!!! TODO !!!

### Full demo

* Check the following LED blinks with 3sec interval. (Note that blinking with 0.2sec interval means runtime error detected.)
* Check USB serial input/output via the RX72N Envision KIT's CN8 USB connector using a terminal software such as TeraTerm.

!!! TODO !!!

When you want information of RX72N Envision KIT, please look at the following pages.<br>
<br>
[https://www.renesas.com/us/en/products/software-tools/boards-and-kits/eval-kits/rx72n-envision-kit.html](https://www.renesas.com/us/en/products/software-tools/boards-and-kits/eval-kits/rx72n-envision-kit.html) (English)<br>
[https://www.renesas.com/jp/ja/products/software-tools/boards-and-kits/eval-kits/rx72n-envision-kit.html](https://www.renesas.com/jp/ja/products/software-tools/boards-and-kits/eval-kits/rx72n-envision-kit.html)  (Japanese)<br>
<br>
[https://github.com/renesas/rx72n-envision-kit/wiki/home](https://github.com/renesas/rx72n-envision-kit/wiki/home) (English)<br>
[https://github.com/renesas/rx72n-envision-kit/wiki/ホーム](https://github.com/renesas/rx72n-envision-kit/wiki/%E3%83%9B%E3%83%BC%E3%83%A0)  (Japanese)<br>
<br>
When you want information of RTOS Demo programs, the following page may give you some hints.<br>
<br>
[https://www.freertos.org/RX700_RX71M_Renesas_GCC_IAR.html](https://www.freertos.org/RX700_RX71M_Renesas_GCC_IAR.html)<br>
<br>
When you want information of RXv3 port layer supporting RXv3's double precision FPU, the following page may help you.<br>
<br>
[https://forums.freertos.org/t/any-plan-of-renesas-rxv3-port-layer-supporting-rxv3s-double-precision-fpu/9931](https://forums.freertos.org/t/any-plan-of-renesas-rxv3-port-layer-supporting-rxv3s-double-precision-fpu/9931)<br>
[https://github.com/FreeRTOS/FreeRTOS-Kernel/pull/104](https://github.com/FreeRTOS/FreeRTOS-Kernel/pull/104)<br>
[https://github.com/FreeRTOS/FreeRTOS/pull/167](https://github.com/FreeRTOS/FreeRTOS/pull/167)<br>

## Project folders

Demo/RX700_RX72N_EnvisionKit_GCC_e2studio/<br>
Demo/RX700_RX72N_EnvisionKit_IAR_e2studio_EWRX/<br>
Demo/RX700_RX72N_EnvisionKit_Renesas_e2studio_CS+/<br>

## Build environment

e2 studio v2020-07 (not including compiler)<br>
\+ GNURX 2020 q2 (8.3.0.202002)<br>
\+ CC-RX V3.02.00<br>
\+ ICCRX V4.14.1.5408<br>
CS+ for CC V8.04.00 (including CC-RX V3.02.00)<br>
EWRX V4.14.1 (including ICCRX V4.14.1.5408)<br>

## Code generator and additional files (necessary only to re-generate code.)

RX SmartConfigurator (e2 studio plugin version) V2.6.0 (included in e2 studio)<br>
RX SmartConfigurator (standalone version) V2.6.0<br>
RX Driver Package V1.26<br>
RX FreeRTOS Package V10.0.3(Rev.1.03)<br>

## Download pages

e2 studio 2020-07 --> [https://www.renesas.com/products/software-tools/tools/ide/e2studio.html#downloads](https://www.renesas.com/products/software-tools/tools/ide/e2studio.html#downloads)<br>
CS+ for CC V8.04.00 --> [https://www.renesas.com/products/software-tools/tools/ide/csplus.html#downloads](https://www.renesas.com/products/software-tools/tools/ide/csplus.html#downloads)<br>
EWRX V4.14.1 --> [https://www.iar.com/iar-embedded-workbench/#!?architecture=RX](https://www.iar.com/iar-embedded-workbench/#!?architecture=RX) (The Kickstart, 64K size-limited version is OK.)<br>
GNURX 2020 q2 (8.3.0.202002) --> [https://gcc-renesas.com/rx-download-toolchains/](https://gcc-renesas.com/rx-download-toolchains/)<br>
RX SmartConfigurator V2.6.0 --> [https://www.renesas.com/products/software-tools/tools/solution-toolkit/smart-configurator.html#downloads](https://www.renesas.com/products/software-tools/tools/solution-toolkit/smart-configurator.html#downloads)<br>
RX Driver Package V1.26 --> [https://www.renesas.com/products/software-tools/software-os-middleware-driver/software-package/rx-driver-package.html#downloads](https://www.renesas.com/products/software-tools/software-os-middleware-driver/software-package/rx-driver-package.html#downloads)<br>
RX FreeRTOS Package V10.0.3(Rev.1.03) --> [https://www.renesas.com/products/software-tools/software-os-middleware-driver/software-package/rx-family-renesas-freertos.html#sampleCodes](https://www.renesas.com/products/software-tools/software-os-middleware-driver/software-package/rx-family-renesas-freertos.html#sampleCodes)<br>

## Install folders (as an example)

e2 studio 2020-07 --> C:\Renesas\e2studio64<br>
CS+ for CC V8.04.00 --> C:\Renesas<br>
EWRX V4.14.1 --> C:\Renesas\EWB\8.4<br>
RX SmartConfigurator --> C:\Renesas<br>

## How to build and run RTOS Demo programs

Connect RX72N Envision KIT's ECN1 micro USB connector and PC' USB port to enable downloading and debugging.

### e2 studio & GNURX/CC-RX/ICCRX

Do the following steps as you usually do (or as RX72N Envision KIT's wiki describes it).

(1) Import the project. (In case of IAR project, setup EWRX path.)<br>
(2) Build it.<br>
(3) Download it then start debugging to run it.<br>

Screen snap shots are as followings:

![](https://github.com/NoMaY-jp/FreeRTOS/wiki/data/RX72N_EnvisionKit_RTOSDemo_11.png)<br>
![](https://github.com/NoMaY-jp/FreeRTOS/wiki/data/RX72N_EnvisionKit_RTOSDemo_15.png)<br>
![](https://github.com/NoMaY-jp/FreeRTOS/wiki/data/RX72N_EnvisionKit_RTOSDemo_12.png)<br>
![](https://github.com/NoMaY-jp/FreeRTOS/wiki/data/RX72N_EnvisionKit_RTOSDemo_13.png)<br>
![](https://github.com/NoMaY-jp/FreeRTOS/wiki/data/RX72N_EnvisionKit_RTOSDemo_14.png)<br>

### CS+ for CC & CC-RX

Do the following steps.

(1) Open the project file 'Demo/RX700_RX72N_EnvisionKit_Renesas_e2studio_CS+/RTOSDemo.mtpj'.<br>
(2) Build it.<br>
(3) Download it then start debugging to run it.<br>

Screen snap shots are as followings:

![](https://github.com/NoMaY-jp/FreeRTOS/wiki/data/RX72N_EnvisionKit_RTOSDemo_21.png)<br>
![](https://github.com/NoMaY-jp/FreeRTOS/wiki/data/RX72N_EnvisionKit_RTOSDemo_22.png)<br>
![](https://github.com/NoMaY-jp/FreeRTOS/wiki/data/RX72N_EnvisionKit_RTOSDemo_23.png)<br>
![](https://github.com/NoMaY-jp/FreeRTOS/wiki/data/RX72N_EnvisionKit_RTOSDemo_24.png)<br>

### EWRX & ICCRX

Do the following steps.

(1) Open the workspace file 'Demo/RX700_RX72N_EnvisionKit_IAR_e2studio_EWRX/RTOSDemo.eww'.<br>
(2) Build it.<br>
(3) Download it then start debugging to run it.<br>

Screen snap shots are as followings:

![](https://github.com/NoMaY-jp/FreeRTOS/wiki/data/RX72N_EnvisionKit_RTOSDemo_31.png)<br>
![](https://github.com/NoMaY-jp/FreeRTOS/wiki/data/RX72N_EnvisionKit_RTOSDemo_32.png)<br>
![](https://github.com/NoMaY-jp/FreeRTOS/wiki/data/RX72N_EnvisionKit_RTOSDemo_33.png)<br>
![](https://github.com/NoMaY-jp/FreeRTOS/wiki/data/RX72N_EnvisionKit_RTOSDemo_34.png)<br>

## How to confirm RTOS Demo programs

### Simple Blinky Demo

* Check the following LED blinks with 0.2sec interval.

### Full Demo

* Check the following LED blinks with 3sec interval. (Note that blinking with 0.2sec interval means runtime error detected.)
* Check USB serial input/output via RX72N Envision KIT's CN8 micro USB connector using a terminal software such as TeraTerm.

### LED

![](https://github.com/NoMaY-jp/FreeRTOS/wiki/data/RX72N_EnvisionKit_RTOSDemo_1.jpg)<br>

### USB serial

![](https://github.com/NoMaY-jp/FreeRTOS/wiki/data/RX72N_EnvisionKit_RTOSDemo_2.png)<br>
![](https://github.com/NoMaY-jp/FreeRTOS/wiki/data/RX72N_EnvisionKit_RTOSDemo_3.png)<br>
![](https://github.com/NoMaY-jp/FreeRTOS/wiki/data/RX72N_EnvisionKit_RTOSDemo_4.png)<br>
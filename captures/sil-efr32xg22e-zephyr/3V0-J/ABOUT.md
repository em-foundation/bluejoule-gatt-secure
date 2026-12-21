<!-- GENERATED FILE — DO NOT EDIT -->

<h1 align="center">Silicon Labs EFR32xG22E · Zephyr</h1>
<h3 align="center">Bench supply · 3V0</h3>


<p align="right"><sub>captured on 2026-12-21 @ 02:14:08<br>generated on 2026-12-21 @ 02:17:29</sub></p>

## Activity




## Platform

- Board model reported by Zephyr: Silicon Labs BRD2710A (xG22 Explorer Kit)
- Zephyr board target: `xg22_ek2710a`
- MCU selected by the board device tree: EFR32MG22E224F512IM40
- Flash: 512 KB
- SRAM: 32 KB
- Software stack: Silicon Labs Zephyr fork, reports Zephyr 4.4.1
- Zephyr repository: `https://github.com/siliconlabssoftware/zephyr`
- Zephyr commit: `f60fcfc44b27852017a302a08dfe236ccf94804a`
- Board target: `xg22_ek2710a`
- Toolchain: Zephyr SDK 1.0.1, GNU Arm GCC 14.3.0
- Tested host environment: Windows; Python 3.13.5, west 1.5.0
- System power management: enabled
- Controller TX-power configuration: 0 dBm
- EM2 debugging: disabled with `SL_POWER_MANAGER_INIT_EMU_EM2_DEBUG_ENABLE=0`
- Ordinary GATT; security and automatic PHY/data-length updates disabled
- Serial console and logging disabled

### References

- [Platform configuration and environment inventory](https://github.com/em-foundation/bluejoule-gatt/tree/RC-26.11/peripheral/platforms/sil-efr32xg22e)
- [Common application and build/load instructions](https://github.com/em-foundation/bluejoule-gatt/tree/RC-26.11/peripheral)

## Power Source

- Power source: regulated bench supply
- State of charge: not applicable
- Battery model: none



## EM&bull;Scope results · JS220

### 🟠&ensp;measured voltage

| &emsp;average&emsp; | &emsp;minimum&emsp; | &emsp;maximum&emsp; | &emsp;standard deviation&emsp;
|:---:|:---:|:---:|:---:|
| 2.997 V | 2.985 V | 3.003 V | 0.001 V |


### 🟠&ensp;sleep

| supply voltage | &emsp;current (avg)&emsp; | &emsp;current (std)&emsp; | &emsp;average power&emsp;
|:---:|:---:|:---:|:---:|
| 3.0 V |  1.2 µA |  3.6 µA |  3.7 µW |

### 🟠&ensp;boundary / closure

| accounting window | sleep window | event duty | closure residual | floor residual |
|:---:|:---:|:---:|:---:|:---:|
| 9.903 s | 0.100 s | 50.491% | 0.000% | -0.2 µA |

### 🟠&ensp;1&thinsp;s score

| &emsp;&emsp;event energy (avg)&emsp;&emsp; | &emsp;&emsp;event energy (std)&emsp;&emsp; | &emsp;&emsp;energy per period&emsp;&emsp; | &emsp;&emsp;energy per day&emsp;&emsp; | &emsp;&emsp;&emsp;**EM&bull;eralds**&emsp;&emsp;&emsp;
|:---:|:---:|:---:|:---:|:---:|
| 706.9 µJ |  0.8 µJ | 708.8 µJ | 61.2 J | 1.31 |

### 🟠&ensp;10&thinsp;s projection

| &emsp;&emsp;event energy (avg)&emsp;&emsp; | &emsp;&emsp;event energy (std)&emsp;&emsp; | &emsp;&emsp;energy per period&emsp;&emsp; | &emsp;&emsp;energy per day&emsp;&emsp; | &emsp;&emsp;&emsp;**EM&bull;eralds**&emsp;&emsp;&emsp;
|:---:|:---:|:---:|:---:|:---:|
| 706.9 µJ |  0.8 µJ | 742.4 µJ |  6.4 J | 12.47 |

## Typical Event

<p align="center"><img src="event-B.png" alt="Event" width="900"></p>


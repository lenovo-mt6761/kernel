# Kernel for Lenovo Tab M8 HD (TB-8505F)

Lenovo publishes the kernel sources in the [Lenovo Open Source Portal](https://support.lenovo.com/ca/en/solutions/ht511330-lenovo-open-source-portal). The devices Tab M8 HD, Tab M8 FHD, and SmartTab M8 uses the same kernel, and each archive provides the configuration for all 3 devices. The branch halium-10-4.9 is based on the kernel for the SmartTab M8, because this kernel is slightly newer. Lenovo does not provide the source for the connectivity drivers. Those were imported from the [Teracube 2e kernel](https://github.com/Teracube-Inc/kernel_teracube_2e-4.9).

| Branch                  | Content                                                      |
| ----------------------- | ------------------------------------------------------------ |
| halium-10-4.9           | Kernel 4.9 with drivers and configuration for Ubuntu Touch   |
| t8505f_s301039_240809   | Kernel for TB-8505F (Tab M8 HD, from the Lenovo OpenSource Portal) |
| tb8505xc_s210169_210527 | Kernel for TB-8505XC (Smart Tab M8, from the Lenovo OpenSource Portal) |
| tb8506xs_s000021_210518 | Kernel for TB8506XS (Tab M8, 3rd gen; from the Lenovo OpenSource Portal) |
| tb300fu_s000037_220831  | Kernel for TB300FU (Tab M8, 4th gen; from the Lenovo OpenSource Portal) |

## Hardware info

| Component                  | Tab M8 HD                                      |
| -------------------------- | ---------------------------------------------- |
| CPU                        | Helio A22 (MT6761)<br />4x 2GHz ARM Cortex-A53 |
| GPU                        | PowerVR GE8320 (660MHz)                        |
| Power Management IC (PMIC) | MT6357                                         |
| Wifi/Bluetooth/GPS Combo   | MT6631                                         |
| LED/Flashlight             | MT6370                                         |
| Charger                    | BQ25601                                        |
| Proximity sensor           | SX9311                                         |
| Touch panel controller     | FT8201                                         |
| Display                    | BOE or INX (Innolux)                           |
| Audio                      | DBMX1 (Dolby)                                  |
| Audio                      | AC107                                          |


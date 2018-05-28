# Microsoft Xbox One Wireless Adapter

* **Model**: 1713
* **VendorID**: 045e
* **ProductID**: 02e6 
* **Chipset**: Mediatek MT7612U(S), according to the Windows Driver
* **Frequency**: 5GHz

## Reversed Protocol Internals
* https://gist.github.com/devkid/4b3bd50760504d1b93ea684cfd3ed895
* https://github.com/paroj/xpad/issues/25

## Drivers for the Chipset
* https://github.com/LorenzoBianconi/mt76
  * made for OpenWRT
  * mac802.11 subsystem based
  * fork includes USB support
* https://github.com/Atamisk/Netgear-A6210/tree/for-4.15
  * compiles on kernel4.16 (branch `for-4.15`)
  * extremely unstable
  * you have to create `/etc/Wireless` and copy the fw by hand
* https://github.com/ulli-kroll/mt7612u
  * compiles on kernel4.16
  * a bit more stable, but may crash the networkmanager
  * unusable interfaces
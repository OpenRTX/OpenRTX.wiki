# Device taxonomy
For OpenRTX we adopt the following convention for device **family**, **platform** and **model**:
* Device **family**: Devices which have similar features
* Device **platform**: Devices who employ the same drivers
* Device **model**: Devices which employ the same drivers and settings

In general there must be **minor changes** between two models of the same platform, like different pin defines\
and **major changes** between models of different platforms, like different baseband model and corresponding driver.

# Supported models
* [x] Means supported
* [ ] Means not supported (yet)
## MDx family
example: Tytera MD380
### MD3x0 Platform
* [x] Tytera MD380, target `md380`
* [ ] Retevis RT3, target `md380`
* [ ] Tytera MD380G, target `md380g`
* [ ] Tytera MD390, target `md390`
* [x] Tytera MD390G, target `md390g`

### MDUV3x0 Platform
* [ ] Tytera MD-UV380, target `mduv380`
* [ ] Retevis RT3s, target `mduv380`
* [ ] Baofeng DM-1701, temporary target `mduv380`
* [x] Tytera MD-UV380G, target `mduv380g`
* [x] Retevis RT3s (GPS), target `mduv380g`
* [ ] Tytera MD-UV390, target `mduv390`
* [ ] Tytera MD-UV390G, target `mduv390g`

## GDx family
example: Radioddity GD77
### GD77 Platform
* [ ] Radioddity GD77, target `gd77`
* [ ] Baofeng DM-1801, target `gd77`
* [ ] Baofeng RD-5R, target `rd5r`
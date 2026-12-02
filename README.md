# niceDAs - A collection of MediaTek signed Download Agents (DAs).
 
MediaTek Download Agents are the small loader binaries that run on a device in BROM/Preloader mode and handle flashing, memory access and partition operations. Tools like [mtkclient](https://github.com/bkerler/mtkclient), SP Flash Tool and similar need a DA that matches the target's hardware. This repo collects **signed** DAs so you can pick the right one for your chipset.
 
> [!WARNING]
> These are low-level flashing loaders. Using the wrong DA, or interrupting a flash, can brick your device. You are responsible for what you flash. Nothing here is official or endorsed by MediaTek or any OEM.
 
## Which DA do I need?
 
A DA is matched to a **chipset**, not to a specific phone model, so one DA covers every device built on that SoC. The reliable way to identify yours is the `hw-code`:
 
- **mtkclient** prints the `hw-code` when the device connects in BROM mode (e.g. `HW code: 0x707` → `MT6768`).
- You can also look up your phone's SoC and map it to its MT number.
Then grab the DA for that chipset and point your flashing tool at it:
 
```bash
mtk payload --loader path/to/DA.bin
```
 
Most tools accept a DA via a `--loader` / `--da` flag or the equivalent GUI field. Check your tool's docs for the exact syntax.
 
## Chipset reference
 
The lists below are **example devices** for each chipset to help you recognize yours — they are not exhaustive. If your phone isn't named but its SoC matches, that DA still applies.
 
### NAMED CHIPSETS (15):
 
**MT6761**

- Helio A22/A20
- Redmi 6A
- Redmi Go
- Nokia 1 Plus
- Realme C2

**MT6765**

- Helio P35/G35
- Oppo A5s/A12
- Redmi 9A/9C
- Realme C11/C15

**MT6768**

- Helio G85/P65
- Redmi Note 9
- Oppo A38/A57
- Realme 6i
- many Infinix / itel models

**MT6771**

- Helio P60/P70
- Oppo F7/F9
- Realme 2 Pro/3
- Vivo V11

**MT6833**

- Dimensity 700
- Realme 8 5G
- Oppo A54 5G
- Redmi Note 11 5G
- Samsung Galaxy A22 5G

**MT6835**

- Dimensity 6100+/6300
- newer budget 5G (incl. TCL; set tag "tcl sv6")

**MT6853**

- Dimensity 720/800U
- Realme 7 5G
- Oppo Reno5 Z
- Redmi Note 9T

**MT6877**

- Dimensity 900/920/1080
- Realme 9 Pro+
- Oppo Reno7/8 Z
- Redmi Note 11 Pro+ 5G

**MT6885**

- Dimensity 1000/1000L
- Oppo Reno3 5G and similar

**MT6893**

- Dimensity 1200
- Realme GT Neo/Master
- Oppo Reno6 5G
- Poco F3 GT

**MT6895**

- Dimensity 8100
- Realme GT Neo3
- Oppo Reno8 Pro
- Redmi K50

**MT6899**

- Dimensity 8300
- Poco X6 Pro
- Redmi K70E class

**MT6983**

- Dimensity 9000
- Vivo X80
- Redmi K50 Pro
- Oppo Find X5 (Dimensity)

**MT6985**

- Dimensity 9200
- Vivo X90
- iQOO 11

**MT6991**

- Dimensity 9400
- Vivo X200
- Oppo Find X8
- OnePlus 13-class

### UNNAMED CHIPSETS (12):
**(newer DA v6 loaders, no marketing name in header)**
 
**hw-code:**
- 0907
- 1172
- 1203
- 1208
- 1209
- 1236
- 1296
- 1375
- 1471
- 1529
- 1585
- 1598

And many more!
 
---
 
## Contributing
 
Got a signed DA that isn't here, or a chipset mapping to add? Open a PR or an issue with the chipset, `hw-code` and the device(s) it covers.
 
## Disclaimer
 
Provided as-is for research and repair. Flashing at your own risk.
 

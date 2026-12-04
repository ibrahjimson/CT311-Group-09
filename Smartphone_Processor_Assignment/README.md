# CT 311: Smartphone Processor (SoC) Identification & Documentation

* **Course:** CT 311
* **Group Number:** Group 09
* **Repository:** `https://github.com`
* **Group Members:**
  1. [IBRAHIM JIMSON MWEMUTSI] — [T24-03-14227]
  2. [HAMIDA ABELA NASSORO]    — [T24-03-15179]
  3. [SUNDI JULIUS KAMANI ]    — [T24-03-15370]
  4. [JOHN CHRIZOSTOM JOSEPH]  — [T24-03-15835]
  5. [DORICE DANFORD SIMILA]   — [T24-03-22353]
  6. [JULIETHA JOSEPH]         — [T24-03-17159]
  7. [SHEILA ABDILAHI]         — [T24-03-17204]
  8. [EVA CHRISTOPHER MSUYA]   — [T23-03-14023]

## Submission Overview
This folder contains Group 09's investigation of the Systems-on-Chip (SoCs) inside eight smartphones used by our group members. We identified each device's hardware variant using device-information utilities (CPU-Z, AIDA64, and iOS System Info/Settings), verified phone-to-SoC matches against official phone and chip manufacturer specifications, documented all six distinct SoCs across our devices, and interpreted the display subsystem capabilities of the Samsung Exynos 9810 inside the Samsung Galaxy S9 (`SM-G960F`).

## Submission Files & Relative Links
* **Full Assignment Report (3 Pages):** [Report.pdf](./Report.pdf)
* **Supporting Evidence & Manufacturer Documentation Folder:** [resources/](./resources/)

## Group Smartphones & Identified SoCs Summary

| No. | Phone Model & Variant | Identified SoC | CPU Core Configuration | Verification Status |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Samsung Galaxy A31 (`SM-A315F`) | MediaTek MT6768 (Helio P65) | 2x Cortex-A75 @ 2.0 GHz + 6x Cortex-A55 @ 1.7 GHz | Verified (`MT6768V/CA`; CPU-Z "Helio G80" label unverified) |
| 2 | Samsung Galaxy A15 4G (`SM-A155F`) | MediaTek Helio G99 (`MT6789V/CD`) | 2x Cortex-A76 @ 2.2 GHz + 6x Cortex-A55 @ 2.0 GHz | Verified |
| 3 | Samsung Galaxy S9 (`SM-G960F`) | Samsung Exynos 9810 | 4x Exynos M3 @ 2.7 GHz + 4x Cortex-A55 @ 1.79 GHz | Verified |
| 4 | Samsung Galaxy Note10+ (`SM-N975U`) | Qualcomm Snapdragon 855 (`SM8150`) | 1x 2.84 GHz + 3x 2.42 GHz + 4x 1.79 GHz (Kryo 485) | Verified (Manufacturer + GSMArena variant mapping) |
| 5 | Samsung Galaxy S10 (`SM-G973U`) | Qualcomm Snapdragon 855 (`SM8150`) | 1x 2.84 GHz + 3x 2.42 GHz + 4x 1.79 GHz (Kryo 485) | Verified (Manufacturer + GSMArena variant mapping) |
| 6 | Samsung Galaxy S10+ (`SM-G975U`) | Qualcomm Snapdragon 855 (`SM8150`) | 1x 2.84 GHz + 3x 2.42 GHz + 4x 1.79 GHz (Kryo 485) | Verified (Manufacturer + GSMArena variant mapping) |
| 7 | Apple iPhone 11 (`A2223`) | Apple A13 Bionic | 2x Lightning (performance) + 4x Thunder (efficiency) | Verified |
| 8 | Apple iPhone 13 Pro (`MLVP3AA/A`) | Apple A15 Bionic (`T8110`) | 2x Avalanche (performance) + 4x Blizzard (efficiency) | Verified |

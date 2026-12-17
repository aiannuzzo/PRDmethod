# PRDmethod 1.0, Learning Edition

Mechanisms and forces for block masonry structures.

PRDmethod computes mechanisms and internal forces of assemblies of rigid blocks with the PRD (Piecewise Rigid Displacement) method, in 2D and in 3D, with Heyman's model and with Coulomb friction. Four analyses are set up in a single graphical interface: equilibrium check, displacement capacity under support settlements, load-bearing capacity and pseudo-static seismic analysis. The analyses run in small displacements in 2D and in 3D, and in large displacements in the plane.

The Learning Edition is free for non-commercial research and teaching, for models of at most 42 solids, supports and welded parts included. This repository holds no source code: it contains this page and the Releases with the installers.

## Download

- Official distribution, Zenodo: https://doi.org/10.5281/zenodo.24869189
- Release on GitHub, with the same files: https://github.com/aiannuzzo/PRDmethod/releases/tag/v1.0

| File | SHA-256 |
|---|---|
| `PRDmethod_1.0_setup.exe` | `df31083cb0730cce4994d7dfe8db4cfd1794e464f7a24f1639416120cee2d12b` |
| `PRDmethod_1.0.pkg` | `3f660edc7ff70091bdc84e74297ced4baba80f2982176e9b763015905b31e47e` |
| `PRDmethod_1.0_user_guide_en.pdf` | `14085c0ecb81c5a0cc2f25cf03ad9a8c145cb1f42e527ff148c02c22aea2350e` |
| `PRDmethod_1.0_user_guide_it.pdf` | `c6b75694f6c1363b72178b907bb50c035aed5b401cdd41477319ed569b4db7c0` |
| `LICENSE.txt` | `3ec1e755a9fa948be33695152294e686163f5e3c32a27c7e7ee1d07ebb02d956` |

Systems: Windows 10 and 11 (64 bit), and macOS 14 Sonoma or later on Macs with an Apple chip (M1 or later). Macs with Intel processors are not supported.

## Installation

### Windows

The installer is not signed with a code-signing certificate. At the first run Windows may show "Windows protected your PC": after checking the SHA-256 of the file, click "More info", then "Run anyway".

### macOS

Double-click `PRDmethod_1.0.pkg`. **The installer is not signed or notarized by Apple, so macOS blocks it the first time it is opened. It is allowed once:**

1. Double-click the file. macOS says that it cannot verify it: click "Done".
2. Open System Settings, then Privacy & Security, and scroll down to Security: the message names the file. Click "Open Anyway".
3. Confirm with the password of the user or with Touch ID, then click "Open Anyway" again.

The installer shows the licence and asks to agree to it, then installs the folder `PRDmethod`, with the program, its `README.txt` and the folder `examples` of the example projects, for all the users of the Mac (in `Applications`, with the password of an administrator) or for the current user only (in the folder `Applications` of the home folder). If macOS blocks PRDmethod at its first opening, the same steps allow it.

At its first start PRDmethod asks, in its window, for the confirmations of the licence: the licence as a whole, then the specific approval of the points that articles 1341 and 1342 of the Italian Civil Code require to be approved in writing. The program opens after both; the confirmations are kept only on the computer. The installation does not change the security settings of macOS.

To uninstall PRDmethod, close it, then move the folder `PRDmethod`, in `Applications`, to the Bin. The settings and the confirmations of the licence stay in `~/Library/Application Support/PRDmethod`, which can be deleted by hand; the projects stay where the user saved them.

## How to cite

If you use PRDmethod in a publication, please cite PRDmethod through its DOI and the papers listed in the Zenodo record that are relevant to your work. Images exported from the program viewers include the CShape Lab logo. Please retain the logo when reproducing these images.

```
Iannuzzo, A. (2026). PRDmethod 1.0, Learning Edition. University of Sannio, Benevento, Italy. Zenodo. https://doi.org/10.5281/zenodo.24869189
```

## Licence

The program is distributed under its licence for use (`LICENSE.txt`): free for non-commercial research and teaching. The user guides are distributed under CC BY-NC-ND 4.0. A licence for other uses may be requested from the author.

PRDmethod 2D, for plane models with Heyman's model and no limit on the number of blocks: https://github.com/aiannuzzo/PRDmethod2D

Antonino Iannuzzo, University of Sannio, Benevento, Italy. Contact: antonino.iannuzzo@unisannio.it

Copyright © 2026 Antonino Iannuzzo. All rights reserved.

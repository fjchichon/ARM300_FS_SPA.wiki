# Basic SerialEM calibration for AFIS
1. ### Introduce a Quantifoil grid
> [!TIP]
> Better if it has a carbon foil over the holes and is clean

2. ### Wait for the machine to be stable
* Emission
* `Degauss`
* Center beam
* Center aperture
* Correct Z `ZbyV`

3. ### Correct the comma by clicking `AlignCommaAndStig` button
![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/00b05a88-dde1-45e7-bed1-67119394b7f3)

4. ### Go to `Navigator`, `Montaging & Grids`, and  `Set Multishot Parameters`...
![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/6982717b-7281-4c88-a91e-56377b9e698d)

5. ### Click on `Calibrate Coma vs IS
![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/49ee4f77-abef-40e2-8f86-89069a0192fc)

6. ### A new menu will appear 
![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/a152db9e-a297-497c-8c35-2f6031262fe8)

> [!NOTE]
> If you create a 7 to 9 mosaic you will see a circle and 4 squares where the calibration occurs. It is crucial if you do not have a continuous carbon foil.
![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/41482b1b-4111-4f7c-866b-48c99d06706b)

> [!TIP]
> 8 microns is ok. If a message claiming the calibration is not ok appears, try to reduce distance. Going from 2 to 5 to 6 to 8 is normal.
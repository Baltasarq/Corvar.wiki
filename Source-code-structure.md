## Device scanning and data aquisition

Bluetooth devices are scanned, and those with a health profile are listed in the [MainActivity](https://github.com/Baltasarq/Corvar/blob/master/app/src/main/java/com/devbaltasarq/corvar/ui/MainActivity.java).

Then the app connects to the band and fetches the data in the [MeasureDirectorActivity](https://github.com/Baltasarq/Corvar/blob/master/app/src/main/java/com/devbaltasarq/corvar/ui/MeasureDirectorActivity.java).

**BasicActivity** is common code to all activities, while **CheckResults** allows to see all results recorder and analyze them using **ResultViewer**. 

## Core Bluetooth section

In order to the above parts to be able to work, they need a [common core infrastructure](https://github.com/Baltasarq/Corvar/tree/master/app/src/main/java/com/devbaltasarq/corvar/core), divided into two main parts:

- [Bluetooth core](https://github.com/Baltasarq/Corvar/tree/master/app/src/main/java/com/devbaltasarq/corvar/core/bluetooth). The code is provided here as a module and should not be called directly, since various interfaces are provided in order to perform the needed operations when the key events are triggered.

- [Result record](https://github.com/Baltasarq/Corvar/blob/master/app/src/main/java/com/devbaltasarq/corvar/core/Result.java) and [Results analyzing](https://github.com/Baltasarq/Corvar/blob/master/app/src/main/java/com/devbaltasarq/corvar/core/ResultAnalyzer.java).

    - **Result** basically allows to store and retrieve a sequence of rr's, recorded as json data.
    - **ResultAnalyzer** takes a **json** file, retrieves its data using **Result**, and then does various calculations in order to get the HRV, the [[Stress level]], etc.


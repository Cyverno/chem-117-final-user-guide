# Loading the app onto a TI-84 Plus CE

Works on Windows and macOS with TI Connect CE. The app is 31 files in the
[`programs/`](programs) folder. You need all of them.

## 1. Get the files

Download this repo (green **Code** button, then **Download ZIP**) and unzip it. The files are in the `programs` folder.

## 2. Install TI Connect CE

Download and install it (free) from Texas Instruments:

https://education.ti.com/en/software/details/en/CA9C74CAD02440A69FDC7189D7E1B6C2/swticonnectcesoftware

## 3. Send the files

1. Connect the calculator to the computer with its USB cable and turn it on.
2. Open TI Connect CE. The calculator should appear in the list of devices.
3. Open the **Calculator Explorer** (the file browser icon).
4. Open the `programs` folder on your computer, select all 31 `.8xp` files (Ctrl+A on Windows, Cmd+A on macOS), and drag them into the Calculator Explorer window.
5. If it asks where to put them, choose **RAM**, not Archive.

The files need about 115 KB of free RAM. If the transfer fails for lack of space, archive or delete other programs first (**2nd**, **MEM**, **2: Mem Mgmt/Del**).

## 4. Run it

On the calculator press **PRGM**, choose **CHEMFIN**, and press **ENTER** twice. The other programs in the list (names starting with `ZF`) are parts of the app and run automatically.

Check that `CHEMFIN` and 30 `ZF...` programs are listed. If one is missing, send it again.

See the [README](README.md) for how to use the app. Press-to-Test mode turns off all programs.

## Other apps in this repo

The same steps work for the earlier apps. Load every file from the one folder for your calculator:

- [Midterm 1](midterm-1-oct17): `programs-ti84-plus-ce` or `programs-ti84-plus`, then run `CHEM117`.
- [Midterm 2](midterm-2-nov17): `programs-ti84-plus-ce` (the Evo folder needs TI Connect Evo), then run `CHEMMT2`.

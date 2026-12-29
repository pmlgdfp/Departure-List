# Departure List

The departure list of your airport.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/Departure-List/releases/latest) · [Manual in PDF](manual/Departure-List-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Departure-List/total?label=downloads)

![Departure List](images/departure-list.png)

## Install and use, in short

1. Download [`Departure-List-Quick.exe`](https://github.com/pmlgdfp/Departure-List/releases/latest/download/Departure-List-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope: it is already on.
3. The window appears on the radar. Type `.LFRDEP` and press <kbd>Enter</kbd> to close it or open it again.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## Introduction

### What it is

The **Departure List** shows the flights about to leave your airport, with the slot, the stand, the SID, the squawk, the cleared level and the state. It also brings the **Global Departure List**, with the flights about to leave aerodromes without a tower.

### What it is for

- See at once who still needs a clearance.
- Give SID, level and squawk without opening the flight plan.
- Mark the ground state of the flight.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/Departure-List/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Departure-List-Quick.exe`](https://github.com/pmlgdfp/Departure-List/releases/latest/download/Departure-List-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`Departure-List-Setup.exe`](https://github.com/pmlgdfp/Departure-List/releases/latest/download/Departure-List-Setup.exe) | Normal. Installer where you choose the folder. |
| [`Departure-List.zip`](https://github.com/pmlgdfp/Departure-List/releases/latest/download/Departure-List.zip) | The plug-in, this manual and the licences, to copy by hand. |
| [`Departure-List.dll`](https://github.com/pmlgdfp/Departure-List/releases/latest/download/Departure-List.dll) | Only the plug-in. |

### The quick way

1. Close EuroScope.
2. Double-click **Departure-List-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, open EuroScope: **Departure List** is already on in every profile of the package of your vACC.

> [!TIP]
> To take it out, open **Departure-List-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way, with the installer

1. Close EuroScope.
2. Open **Departure-List-Setup.exe**.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends. Then load the plug-in in EuroScope, as shown below.

### By hand

1. Close EuroScope.
2. Copy **Departure-List.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### The list that was there

The quick way and the installer close the same list that the package of the vACC opens. By hand, close it yourself in its corner: EuroScope remembers it.

### Loading the plug-in in EuroScope

Only for the normal way and by hand. The quick way already does this.

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **Departure-List.dll**.
3. Click **Departure List** in the list at the top. Below it, move the displays where you want to see it (for example, **Standard ES radar screen**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** open **Departure-List-Quick.exe** of the new version, or close EuroScope and install over it. The positions of the windows are kept.

**To remove:** open **Departure-List-Quick.exe** again and answer **Yes**. By hand: in **OTHER SET** > **Plug-ins...**, select **Departure List**, press **Unload** and delete the file. EuroScope goes back to what it was.

### Which airport

The plug-in works with the airport of your callsign: with `LPPT_TWR` it is Lisbon, with `EGLL_GND` it is Heathrow. If the callsign does not tell (at a centre, for example), it uses the airport of the active runway in EuroScope.

To choose by hand, type `.LFRAIRPORT` and the ICAO code, for example `.LFRAIRPORT EGLL`. `.LFRAIRPORT` alone goes back to automatic.

## The window

### The Departure List

![The Departure List](images/departure-list-numbered.png)

| No. | What it is |
|---|---|
| **1** | Title bar: drag it to move the window. The square on the right closes it. |
| **2** | Menus of the list: see the next chapter. |
| **3** | Column headers. |
| **4** | One flight per line, always in green. |

### The Global Departure List

![The Global Departure List](images/global-departure-list-numbered.png)

### The columns

| Name | Meaning |
|---|---|
| **C/S** | Callsign. |
| **CTOT** | Slot time, if there is one. |
| **ATYPE** | Aircraft type. |
| **STD** | Stand. |
| **ADES** | Destination. |
| **SID** | Assigned departure, or **RWY HDG**, a heading or a point. |
| **ASSR** | Assigned squawk. |
| **CFL** | Cleared level, in hundreds of feet. |
| Box | Ticked: the clearance has been given. |
| **STS** | State: START UP, PUSH, TAXI... |
| **TEXT2** | Your own free text. |

## Step by step

### Opening and closing

1. Type `.LFRDEP` and press <kbd>Enter</kbd>. The list appears.
2. Drag the title bar to where you want it.
3. Next time it opens in the same place, open or closed as you left it.

### Giving the clearance

1. Click the field you want to change (**SID**, **ASSR**, **CFL** or **STD**).
2. Choose the value in the list that opens. The mouse wheel goes up and down.
3. Read the clearance to the pilot and click the box: it gets a tick.
4. Click **STS** to give the next state.
5. For after take-off, the list of the **SID** also has **RWY HDG**, **HDG...** (a heading) and **DCT...** (a point). The column shows it until the aircraft takes off, also on the other controllers with the plug-in.

### Departures from aerodromes without a tower

1. Type `.LFRGDL` and press <kbd>Enter</kbd>: the **Global Departure List** opens. Do it again to close it.
2. Give the squawk in the **ASSR** column.
3. Click the **DEP** column, which shows the next step: **EST** opens the TopSky window where you give the clearance, **DEP** marks the departure and **ABT** cancels it.
4. Tower and approach see the aerodromes up to 60 NM away. A centre sees those of the whole country.

### Working with the list

1. **View** chooses whether the header is shown and which columns you see. **Default** goes back to the start.
2. **Font** changes the letter size: **Small**, **Medium** or **Large**.
3. The next word is the order. Click it to choose another one.
4. **Reduced** shows the short list.
5. A word in blue means that the filter or the order is not the usual one.

## Commands

| Command | What it does |
|---|---|
| `.LFRDEP` | Opens or closes the list. |
| `.LFRGDL` | Opens or closes the Global Departure List. |
| `.LFRAIRPORT XXXX` | Chooses the airport. |

## If something goes wrong

| Problem | What to do |
|---|---|
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Departure-List/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `core/parts.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Departure-List
```

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.

# Install Guide

[OUTDATED] This install guide is still mostly accurate, but we now have additional options since the pictures were created that make the install process even smoother.

Ou Dedatai can be used to install and maintain a Logos Bible Software installation on platforms that use Wine. The installer has three different interfaces: a Command Line Interface (CLI), a Text User Interface (TUI), and a Graphical User Interface (GUI). This page is provided as a walk-through for getting Logos Bible Software up and running.

First you will need to download the program. You can find releases on the following page.

https://github.com/FaithLife-Community/LogosLinuxInstaller/releases

The program includes a self-update utility so that after you download it once, you can keep it up-to-date without having to return to GitHub.

When you download the program, you need to make it executable. This can be done on the CLI as follows.

```
chmod 700 ~/Downloads/oudedetai
```

Alternatively you can do this through your desktop's GUI, usually by right clicking the downloaded binary and then enabling the executable bit. On KDE Plasma, you find this in the `Permissions` tab.

![image](https://github.com/FaithLife-Community/LogosLinuxInstaller/assets/16613290/5a4141d1-998a-4d1c-8740-155d6370b9af)

## CLI

The CLI can initiate an install by executing the script as follows:

```
./oudedetai --install-app
```

For all other intents and purposes, the program will operate as if it were the TUI from here out. The TUI and the CLI differ in that the TUI presents a persistent interface. When an option is run from the TUI, the user will be returned to the TUI menu system. The CLI executes a command and then returns the user to their CLI.

For this reason, installing the app is best done through the TUI or the GUI. The CLI is helpful if you want to override some specific functionality. For instance, you can use the `-c` flag to declare a specific config file, or the `-K` and `-F` flags can be used to skip checking dependencies and installing the Microsoft core fonts. These flags can also be used when running the TUI and the GUI.

## TUI

You can launch the TUI by executing the program from a CLI:

```
./oudedetai
```

On running the program, you will be presented with a basic menu.

![image](https://github.com/FaithLife-Community/LogosLinuxInstaller/assets/16613290/ea0fb3e7-5bd0-44b8-962e-a076e4971f6d)

Select `Install Logos Bible Software`.

![image](https://github.com/FaithLife-Community/LogosLinuxInstaller/assets/16613290/61abee61-bed5-4799-aa79-d0f59f64e704)

Select your FaithLife product: Logos or Verbum.

![image](https://github.com/FaithLife-Community/LogosLinuxInstaller/assets/16613290/be3787fd-a2e9-4e22-aaa0-7850d60f4606)

Select the version of the product you want to install.

NOTE: Support for Logos 9 will be removed in a [future update](https://github.com/FaithLife-Community/LogosLinuxInstaller/issues/53).

After you select your release version, the program will then begin checking your system to verify it has all dependencies associated with your distribution.

NOTE: Not all distributions may be supported.

The program will attempt to install the dependencies automatically.

![image](https://github.com/FaithLife-Community/LogosLinuxInstaller/assets/16613290/048745e0-0671-46c8-8a1a-cabc90ef9b05)

Now choose the release version you want to install. The most recent is at the top.

NOTE: Linux cannot currently run Logos 30+ due to needing some new Wine configuration. See [this issue](https://github.com/FaithLife-Community/LogosLinuxInstaller/issues/22).

After this, the program will then scan your system for available Wine binaries. Wine is the key piece of software that allows us to run Logos Bible Software on Linux.

![image](https://github.com/FaithLife-Community/LogosLinuxInstaller/assets/16613290/5a38aa08-89ac-4a16-9908-b78dcb9d0e08)

Now choose the Wine binary you wish to use. The program will strip unusable binaries from the list. The topmost item is an AppImage that can be downloaded from the Internet. This is our recommended AppImage. You can find these at the following repository.

https://github.com/FaithLife-Community/wine-appimages

The program will attempt to reuse anything it downloads to save on data usage.

Once you have navigated these menus, the program will begin working in the background. You will be presented with one more menu.

![image](https://github.com/FaithLife-Community/LogosLinuxInstaller/assets/16613290/4ebf8552-a5bb-4795-bbb1-6b215cc69ec7)

Now you must choose the source of winetricks. Winetricks is a helper script for easily maintaining Wine and modifying the Wine bottle. A Wine bottle is the name for referring to a Wine installation created from the Wine binary. If your local winetricks will suffice, the script will indicate you can use it, as the screenshot above.

Now the script will begin doing more configuration of the Wine bottle. Besides checking your distribution's dependencies, this is the longest part of the install. Here the program will begin installing needed Microsoft fonts, Windows library files, setting necessary registry files, setting font smoothing, and setting the renderer.

After this, the script will download the Logos Bible Software executable and then it will begin the Logos installation by executing the MSI file. You should now see the following window.

![image](https://github.com/FaithLife-Community/LogosLinuxInstaller/assets/16613290/ea6eb1bb-9ff4-4396-ad74-5887ef59e64d)

Proceed with your Logos Bible Software installation as normal.

Once done, the TUI will return to the control panel menu. You will now have a bunch of new options available to you.

![image](https://github.com/FaithLife-Community/LogosLinuxInstaller/assets/16613290/f4eb8b33-a8aa-4b0c-b182-c68d5714aacc)

The installer will place shortcuts on your system, one for launching Logos and one for launching the control panel. You can also launch Logos from the control panel by choosing `Run Logos`.

## GUI

You can run the GUI version of the program either by double-clicking the downloaded binary (again, named `oudedetai`) or by running the following in the CLI:

```
DIALOG=tk ./oudedetai
```

When you run the program and do not have an existing install, you will see something like the following in the control panel.

![image](https://github.com/FaithLife-Community/LogosLinuxInstaller/assets/16613290/018e1b1a-1c41-4fb0-adcb-081d65b2345e)

Click the `Install` button.

When you do, a new panel will appear: this is the installer panel.

![image](https://github.com/FaithLife-Community/LogosLinuxInstaller/assets/16613290/28943a1a-c3d5-441c-b487-664fdc80fd16)

The installer panel requires selecting numerous fields. Fill in each field.

![image](https://github.com/FaithLife-Community/LogosLinuxInstaller/assets/16613290/19d568ae-1c9f-4a38-aa55-84d765ac9ba1)

Before you can choose the release, you will need to hit the `Get Release List` button.

Once you select a release, hit the `Get EXE List` button.

Once you are satisfied with your selections, click the `Install` button.

Once you hit the install button, you will see the Status Bar begin reporting the program's ongoing work. Various things will be done in the background, such as installing needed Microsoft fonts, Windows library files, setting necessary registry files, setting font smoothing, and setting the renderer.

After this, the script will download the Logos Bible Software executable and then it will begin the Logos installation by executing the MSI file. You should now see the following window.

![image](https://github.com/FaithLife-Community/LogosLinuxInstaller/assets/16613290/ea6eb1bb-9ff4-4396-ad74-5887ef59e64d)

Proceed with your Logos Bible Software installation as normal.

Once done, the GUI will return to the control panel menu. You will now have a bunch of new options available to you.

![image](https://github.com/FaithLife-Community/LogosLinuxInstaller/assets/16613290/9992663d-efa7-45d3-87d6-caef7bd511b4)

The installer will place shortcuts on your system, one for launching Logos and one for launching the control panel. You can also launch Logos from the control panel by choosing `Run Logos`.
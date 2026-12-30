# BIMigo

A sidekick for BIM coordinators whose team works on a local server and shares Revit models through Autodesk Construction Cloud (ACC).

**[Download BIMigo for Windows](https://github.com/MostafaSR99/BIMigo-app/releases/latest)** · [Read the documentation (PDF)](BIMigo-Documentation.pdf)

![BIMigo's main window with made-up projects](images/main-window.png)

## What it does

- **Consume:** copies other teams' new models from ACC to your server, and refuses files that aren't fully downloaded.
- **Remind:** tells you when a discipline is due or overdue to share.
- **Transmit:** packages your models with their links repaired, ready to send.
- **Publish:** puts each model in its own ACC folder, after you confirm the list.
- **Export NWC:** exports models for Navisworks in the background.
- **Email:** drafts the announcement for you to check and send.

## Is it for you?

It is made for companies whose internal common data environment (CDE) is a local server. If your team already works fully in the cloud, you don't need it.

You need:

- Windows (64-bit) with Autodesk Desktop Connector
- Revit 2024 with the Navisworks NWC exporter, only for NWC export
- Revit 2024 with eTransmit, only for cleaning up copies

## Install

1. On the [download page](https://github.com/MostafaSR99/BIMigo-app/releases/latest), choose `BIMigo-Setup-3.2.1.exe`.
2. Open it and choose **Install BIMigo**. It installs for your Windows account only, without administrator rights.

The installer isn't digitally signed, so Windows may say it's from an unknown publisher. Only use the file from this page. To check that you have the right one, compare its SHA-256 code in PowerShell:

```powershell
Get-FileHash .\BIMigo-Setup-3.2.1.exe
```

```text
5409B9BF820780DF911BC813A1A59C53A3B0AF25986CF1EFC99AC6BAD92B5E0C
```

## Before you use it on real projects

- Try it on a test project first, above all publishing. It replaces models in your ACC folders, and everyone on the project gets the new version.
- Consuming replaces the files in the server folder you choose. Never choose a folder your team models in.
- Clean-up and NWC export have been tested with Revit 2024 only.

## Questions and problems

Open an [issue](https://github.com/MostafaSR99/BIMigo-app/issues). Issues are public, so leave out project names, people and folder paths.

## Terms

BIMigo is free to use, also at work, without any warranty. See the [license](LICENSE.txt).

BIMigo is an independent tool, not affiliated with or endorsed by Autodesk. Autodesk, Revit and Navisworks are trademarks of Autodesk, Inc. All screenshots show made-up projects.

Developed by Mostafa Rashed, BIM Coordinator. [LinkedIn](https://www.linkedin.com/in/MostafaSRashed)

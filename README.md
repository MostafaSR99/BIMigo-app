# BIMigo

A sidekick for BIM coordinators whose team works on a local server and shares Revit models in the cloud.

### [Download BIMigo 1.0.0 for Windows](https://github.com/MostafaSR99/BIMigo-app/releases/latest)

Free to use, also at work. No administrator rights needed.

> [!IMPORTANT]
> Try BIMigo on a test project first, above all publishing. It replaces models in your cloud folders, and everyone on the project gets the new version.

## Contents

- [What BIMigo does](#what-bimigo-does)
- [Install and update](#install-and-update)
- [Set up a project](#set-up-a-project)
- [The main window](#the-main-window)
- [Consume models](#consume-models)
- [Transmit models](#transmit-models)
- [Publish to the cloud](#publish-to-the-cloud)
- [Export NWCs](#export-nwcs)
- [Contacts and the email draft](#contacts-and-the-email-draft)
- [Safety rules](#safety-rules)
- [Troubleshooting](#troubleshooting)
- [Limits and technical notes](#limits-and-technical-notes)
- [Questions and problems](#questions-and-problems)
- [Terms](#terms)

## What BIMigo does

BIMigo is a Windows app for BIM coordinators whose team works on a local server and shares Revit models in the cloud. It watches the project folders, says what needs doing, and does the copying, packaging and exporting. This documentation describes version 1.0.0.

It is made for companies whose internal common data environment (CDE) is a local server. The server and the cloud aren’t connected, so someone carries models between them by hand, and BIMigo takes over that work. Teams that already work fully in the cloud don’t need it.

| Job | What BIMigo does |
| --- | --- |
| Consume | Copies other teams’ new models from the cloud to your server |
| Publish reminders | Tells you when a discipline is due or overdue to share |
| Transmit | Packages your models with their links, ready to send |
| Publish | Puts the packaged models in their cloud folders |
| Export NWC | Exports models for Navisworks in the background |
| Email | Drafts the announcement for you to check and send |

![Diagram: other teams' models go from the cloud to your server with Consume. Your live models go through a package or as NWCs to the cloud, with Transmit, Export and Publish](images/how-models-move.png)

Four words appear throughout the app:

- **Cloud folder:** a discipline’s shared folder on your PC, kept in sync by Autodesk Desktop Connector.
- **Server folder:** where consumed models are copied for your team to link.
- **Live model:** a model your own team works in, on your server.
- **Package:** the folder of copies that a transmittal makes.

## Install and update

BIMigo installs from one file, for your Windows account only, without administrator rights.

### What you need

- Windows with Autodesk Desktop Connector, signed in to your cloud projects.
- Revit 2024 with Autodesk’s Navisworks NWC exporter for NWC export, and with eTransmit for clean-up. Everything else works without Revit.
- Outlook for the email draft, or another default mail app.

### Install

1. Download `BIMigo-Setup-1.0.0.exe` from the [latest release](https://github.com/MostafaSR99/BIMigo-app/releases/latest) and open it.
2. Keep **Start with Windows, so reminders arrive** ticked.
3. Choose **Install BIMigo**.

The installer isn’t signed yet, so Windows may warn about an unknown publisher. Only use the file from this page. To check that you have the right one, run this in PowerShell and compare the code:

```powershell
Get-FileHash .\BIMigo-Setup-1.0.0.exe
```

```text
B23D0367FF5DB4BD814A660DBF40E5A1B9D7134A5EF0286BA400F4B12E0BE591
```

### Update or remove

To update, open the newer setup file. Your projects, contacts and settings stay. To remove BIMigo, use **Installed apps** in Windows Settings.

Closing the window doesn’t stop BIMigo: it keeps checking from the tray, next to the clock. To stop it, right-click the tray icon and choose **Exit**.

## Set up a project

A project needs a name, its publishing days, and a cloud folder for each discipline. Choose **Add project** in the main window, fill in the form and choose **Save project**.

![The project form with its name, publishing days and disciplines](images/project-form.png)

| Field | What to enter |
| --- | --- |
| Publishing days and time | When your team shares models. Pick one day or several |
| Shared folder link | Optional. The cloud folder’s web address, for the email |
| Code | The discipline, such as ARC, STR, MEP or ID |
| Cloud folder | The discipline’s model folder in Desktop Connector |
| Server folder | Where consumed models are copied. Not needed for a live discipline |
| File types | `*.rvt` unless you need more, such as `*.rvt;*.nwc` |
| To transmit | The main models to send, usually the federated or sheets model |
| NWC folder in the cloud | Leave empty to use the `NWC` or `NVS` folder next to the `RVT` folder |

Tick **Live on the server** for the disciplines your own team models. Nothing is copied for them and they get no new-model alerts, but publish reminders still apply.

To change a project later, choose **Edit**. **Remove project**, in the **⋯** menu, only forgets the settings. It deletes no models or folders.

## The main window

The headline says what needs doing across all projects, and each discipline has a row of status buttons. BIMigo checks the folders every 60 seconds, or when you choose **Check now**. Buttons that need attention glow softly.

![The main window with one project open and two collapsed](images/main-window.png)

### Publish

| Status | Meaning |
| --- | --- |
| Published | The newest model in the cloud is no more than 7 days old |
| Publish today | It’s a publishing day, the time has passed, and nothing was published today |
| Overdue | Nothing was published in the 7 days before the last publishing time, or since |
| Next publish | Nothing is due. The next publishing day is shown |

Choosing this button opens the cloud folder. It doesn’t publish anything.

### New models

| Status | Meaning |
| --- | --- |
| 2 new models | The cloud has models that are newer than your server copies, or missing there. Choose it to see the list |
| Up to date | The server has the same models as the cloud |
| No server folder | Set one with **Edit** to get these alerts |
| Not used | The discipline is live on the server |

Windows notifications announce new models, publishing days and overdue disciplines. Publish reminders come at most once a day for each discipline.

## Consume models

**Consume** copies a discipline’s models from the cloud folder to the server folder and replaces files with the same name. **Consume all** does it for every discipline in the project that isn’t live.

1. Choose **2 new models** to see what changed, or go straight to **Consume**.
2. Wait for the button to say how many models were copied.
3. Choose the copy button under **Message** to get a ready text for your team, then paste it into Teams or an email.

![The list of new models, with their dates in the cloud and on the server](images/new-models.png)

- Models that are already up to date are skipped. To copy them anyway, right-click **Consume** and choose **Copy everything again**.
- Every file is checked while it’s copied. One that Desktop Connector hasn’t fully downloaded is refused, and your server copy stays as it was.
- Only the cloud folder itself is read, not the folders inside it.

## Transmit models

**Transmit** copies your main models and their links into a new dated folder and repairs the links, so the package opens as it is. Your own models are only read.

1. **Models:** tick the disciplines to send.
2. **Links:** choose which linked models go along. Links you leave out stay listed in Revit, but unloaded. Consumed models are never included, because they belong to other teams.
3. **Clean up:** optional. Purge unused items, or remove worksets, sheets and views from the copies.
4. **Destination:** choose the output folder and the folders inside it, and whether to open an email draft.
5. **Review:** check the summary, then choose **Transmit**.

BIMigo remembers these choices for each project.

### Folders inside the package

- **Same folders as in the cloud:** each model goes into the folder it has there, and the links are written to match.
- **All in one folder:** the package is flat. Publishing still puts each model in its own folder in the cloud.

With the first choice, the **Destination** step lists every model with its folder:

| Status | What to do |
| --- | --- |
| Same place | Nothing. The model is already in the cloud |
| New, check the folder | BIMigo suggests a folder. Change it if it’s wrong |
| In two folders. Choose one | Pick the folder that counts |
| Choose a folder | Pick a folder, or **Not in the cloud** to leave it out when you publish |
| Cloud folder not found | Check the discipline’s folder with **Edit** |

![The Destination step with the folder and status of each model](images/transmit-folders.png)

### After it finishes

The result lists every model that failed or wasn’t cleaned up, with the reason. If models are missing, fix the cause and choose **Transmit** again for the rest. Each package also contains `_TransmittalReport.txt` with everything that was included and left out.

Stopping lets the current model finish first. Don’t send a package that was stopped halfway.

## Publish to the cloud

Publishing replaces each model wherever it is in the cloud’s shared folder, and everyone on the project gets the new version. **Publish** appears in the transmit window after a successful transmittal. Once that window is closed, transmit again to publish.

1. Choose **Publish** in the finished transmittal.
2. Check **Goes to** and **In the cloud now** for every model. Choose **Don’t publish** for any you want to leave out.
3. Choose **Publish** with the number of models.
4. Keep Desktop Connector running until it has uploaded them.

![The Publish window with the folder each model goes to](images/publish.png)

### How a folder is chosen

- BIMigo looks for the same file name in the discipline’s own folders first, then in the rest of the shared folder.
- Folders with “archive” or “superseded” in their name are ignored.
- A new model gets a suggested folder, and a model in two folders needs your choice.
- A renamed model counts as new. The old file stays in the cloud.

Links are adjusted to the cloud folders in a temporary copy, so the package itself stays as it is. A link to a model that isn’t in the cloud is unloaded.

## Export NWCs

**Export NWC** opens each model in a background Revit, puts its Navisworks view back to your saved settings and exports it. You can keep working meanwhile, and the models themselves don’t change.

1. Choose **Add models** and pick the live models on your server.
2. Choose **Read**. BIMigo looks up each model’s 3D views, worksets, links and categories.
3. Open **Settings** for a model, check its view and choices, and save.
4. Tick the models and choose **Export**.
5. Check the result, then choose **Publish** to copy the NWCs to their cloud folders.

![The list of models to export, with their state](images/export-nwc.png)

### Settings for each model

| Page | What you decide |
| --- | --- |
| View | The 3D view to export |
| Export settings | The same options as Revit’s own NWC export. They can be used for every model on the list |
| Worksets | Which worksets the NWC shows |
| Links | Which linked models the NWC shows |
| Categories | Which categories the NWC shows |

![The Worksets page, with a new workset left unticked](images/nwc-worksets.png)

### How the view is corrected

- Elements hidden by hand after you saved the settings are shown again. The section box and filters stay as they are in the model.
- New worksets and links stay hidden until you check them. The result names them.
- A workset you untick is hidden in that model only. A workset the view already hides is hidden in linked models too, as in Revit.
- A category you untick can also disappear from linked models.
- To put linked models inside the NWC, tick **Convert linked files**.

Some models only open if Revit deletes something, such as a dimension that lost its reference. BIMigo allows that in the temporary copy as a last resort and tells you what was deleted. If building elements are missing from the NWC because of it, the model gets a warning.

## Contacts and the email draft

One email template serves every project, and each project fills in its own people. After a complete transmittal, BIMigo opens the email as a draft. You check it and send it yourself.

### Contacts

Choose **Contacts** on a project and give each person a title, such as “BIM managers”, with their name, company and email address. For a long list, choose **Export** to get a form for Excel, fill it in, and choose **Import**.

### Email template

Choose **Email template** in the main window. Put titles in **To** and **Cc**, and placeholders in the subject and text. **Open a test draft** shows the result with example values.

![The email template with its placeholders and a preview](images/email-template.png)

| Placeholder | Fills in |
| --- | --- |
| `{project}` | The project name |
| `{discipline}` | The disciplines sent, such as ARC, STR, & MEP |
| `{discipline names}` | The same, written out |
| `{date}` `{day}` `{time}` | When the package was made |
| `{models}` | The main models |
| `{all models}` | Every model in the package |
| `{count}` `{size}` | The number of models and the total size |
| `{link}` | The project’s shared folder link |
| `{folder}` | Where the package is on your PC |

With desktop Outlook, your signature is added. Without it, the draft opens in your default mail app. If a title has no email address in a project, BIMigo names it so you can add the person.

## Safety rules

BIMigo works on copies and asks before anything reaches other people.

- **Your live models are only read.** Clean-up, link repair and NWC export happen in copies.
- **Nothing reaches the cloud without your confirmation.** You see the full list of models and folders first.
- **Cloud folders stay as they are.** BIMigo never creates, moves or deletes folders or models there. It only adds models or replaces them with a new version.
- **Emails are never sent.** They open as drafts.
- **Incomplete models are refused.** This applies when you consume and when you transmit.

Consuming does replace the models in the server folder. Never choose a folder your team models in. Mark that discipline as live instead.

## Troubleshooting

| What you see | Why | What to do |
| --- | --- | --- |
| Models are “not complete” when you consume | Desktop Connector hasn’t fully downloaded them | In File Explorer, right-click each model and choose **Free up space**, then consume again. If it keeps happening, download it from the cloud in the browser |
| Models are “not copied” | They may be open in Revit on the server | Close them there and consume again |
| Folder not found | The folder was renamed or moved, or the drive isn’t connected | Check the drive, then correct the folder with **Edit** |
| The model keeps changing | Someone is syncing it | Try again in a few minutes |
| The path is too long for Revit | The output folder and the cloud folders together are too long | Choose a shorter output folder, such as `C:\Transmitted` |
| Clean-up can’t be ticked | Revit 2024 or eTransmit isn’t installed | Install it, or transmit without clean-up |
| A model isn’t cleaned up | It’s from another Revit version | It’s in the package, but unchanged. Clean it in its own version if needed |
| Revit asks about an unsigned add-in | BIMigo’s Revit add-in is new or was updated | Choose **Always Load** if you trust BIMigo |
| A linked model is missing from the NWC | Revit couldn’t load the link | Check that the link opens in Revit, then export again |
| A new workset is missing from the NWC | New worksets stay hidden until checked | Choose **Read again**, open **Settings** and tick it |

## Limits and technical notes

### Known limits

- Clean-up works on Revit 2024 models only. NWC export has been tested with Revit 2024 only.
- Settings aren’t shared between computers. Each PC has its own projects and contacts.
- The installer and the Revit add-in aren’t digitally signed.

### Where BIMigo keeps things

| What | Where |
| --- | --- |
| The app | `%LOCALAPPDATA%\Programs\BIMigo` |
| Projects, contacts and settings | `%APPDATA%\BIMigo\data.json` |
| What was read from models for NWC export | `%APPDATA%\BIMigo\nwc` |
| Exported NWCs before publishing | `%LOCALAPPDATA%\BIMigo\NWC` |

To move your setup to another PC, install BIMigo there, close it, and copy the folder `%APPDATA%\BIMigo`. Folder paths that contain your Windows user name need correcting with **Edit**. A new export replaces the project’s earlier NWCs on your PC, so publish or copy them first.

## Questions and problems

Open an [issue](https://github.com/MostafaSR99/BIMigo-app/issues). Issues are public, so leave out project names, people and folder paths.

## Terms

BIMigo is free to use, also at work, without any warranty. See the [license](LICENSE.txt) and the [third-party notices](THIRD-PARTY-NOTICES.txt).

BIMigo is an independent tool, not affiliated with or endorsed by Autodesk. Autodesk, Revit and Navisworks are trademarks of Autodesk, Inc. All screenshots show made-up projects.

Developed by Mostafa Rashed, BIM Coordinator. [LinkedIn](https://www.linkedin.com/in/MostafaSRashed)

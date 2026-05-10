# 4. Project View Detail

[← Home](Home)

---

## Toolbar

<img alt="Project toolbar" src="https://raw.githubusercontent.com/git-user-a/FMView/main/Images/AccountToolBar.PNG" />

The toolbar buttons provide quick access to functions that control project tabs:

| Button | Action |
|--------|--------|
| [Event Log](Event-Log) | Opens the Event Log window |
| [Preferences](Configuration-and-Preferences) | Opens application UI settings |
| [File](FMFile-View) | Opens the FileMan file viewer |
| [Global](Globals-View) | Opens the Global viewer |
| [Routine](Routines-View) | Opens the Routine viewer |
| [RPC](RPC-View) | Opens the RPC viewer |
| [Options](Options-File) | Opens the Options file (#19) viewer |
| Note | Creates a text note |
| [Error Log](VistA-Error-Log) | Opens the Error Log file viewer |
| [Parameters](Parameters-File) | Opens the Parameters file (#8989.5) viewer |
| Close All | Closes all open viewers |
| Close | Closes the active viewer |
| Connect | Reconnects to the server |
| Disconnect | Drops the server connection |

Each opened viewer is added to the project.

---

## Project Items

<img alt="Project items list" src="https://raw.githubusercontent.com/git-user-a/FMView/main/Images/ItemList.PNG" />

> ⚠️ **Performance Note**
>
> The number of items in a project is not limited. Large projects require considerable time to load and save.

---

## Data Viewer

The Data Viewer displays data for the item selected in the project items list. The viewer layout and contents depend on the selected item. The application provides viewers for:

- FileMan files
- Globals
- Routines
- Remote procedures
- Error Log file
- Options file

---

## Status Bar

The status bar displays the name of the viewed item, the RPC used to retrieve data, and the connection status.

<img alt="Status bar" src="https://raw.githubusercontent.com/git-user-a/FMView/main/Images/StatusBar.PNG" />

---

[← Screen Layout](Screen-Layout) | [Home](Home) | [Next: Globals View →](Globals-View)

# 3. Screen Layout

[← Home](Home)

---

## Default Layout

The application window consists of three main areas:

- **Title bar** — top green rectangle
- **Project view** — middle blue rectangle
- **Project list** — bottom green rectangle

<img width="925" align=center height="614" alt="MainWindowLayout" src="https://github.com/user-attachments/assets/2f2ef063-77b3-480c-83c5-2beb5bf057ae" />

---

## Title Bar

The title bar is located at the top-right corner of the application window.
<p align=center>
<img width="473" height="26" alt="CustomTitleBar" src="https://github.com/user-attachments/assets/6d8bab24-e05a-47dd-8a52-0444590ad776" />
</p>
It contains the following buttons (from left to right):

- Switch from the title bar to the window main menu
- Open the account list for viewing or editing
- Enter the master password
- Reconnect all accounts
- Save current preferences to a file
- Load preferences from a file
- Add a new project tab
- Close the current project tab
- About (application information)
- FileMan help (link to HardHats.org)
- Application user manual
- Standard Minimize, Maximize, and Close window buttons

> ℹ️ **Tip**
>
> Hover the mouse pointer over any button to see its tooltip description.


---

## Project View

An FMView *project* is a set of data views associated with the same VistA account. Project definitions are saved between user sessions in the configuration file, and projects are automatically restored the next time the application is started.

> ⚠️ **Performance Note**
>
> The number of views in a project is not limited; however, restoring large projects may take a significant amount of time.

Every project view includes:

- Toolbar (red)
- List of project items (blue)
- Data Viewer (green)
- Status bar (purple)

<img width="922" align="center" height="565" alt="DataView" src="https://github.com/user-attachments/assets/a8a70f43-8789-4815-9594-9c04bb7e4d5e" />

---


## Project List

By default, the project list is displayed at the bottom of the application window:
<p align=center>
<img width="922" height="24" alt="ViewerList" src="https://github.com/user-attachments/assets/fd65fa2d-7d36-422c-8057-719d7ced9a05" />
</p>
Each project has a tab associated with its project window. The title of the currently selected project tab is shown in **bold**.

---
[← Quick Start](Quick-Start) | [Home](Home) | [Next: Project View Detail →](Project-View-Detail)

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

<img alt="Custom title bar" src="https://raw.githubusercontent.com/git-user-a/FMView/main/Images/CustomTitleBar.png" />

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

<img alt="Project view layout" src="https://raw.githubusercontent.com/git-user-a/FMView/main/Images/DataView.png" />

---

## Project List

By default, the project list is displayed at the bottom of the application window:

<img alt="Project list" src="https://raw.githubusercontent.com/git-user-a/FMView/main/Images/ViewerList.png" />

Each project has a tab associated with its project window. The title of the currently selected project tab is shown in **bold**.

---

[← Quick Start](Quick-Start) | [Home](Home) | [Next: Project View Detail →](Project-View-Detail)

# 7. Routines View

[← Home](Home)

---

## Opening the Routines Viewer

1. Click the **Routine** button on the Account toolbar.
2. The routine selection dialog opens:

   <img alt="Routine selection dialog" src="https://raw.githubusercontent.com/git-user-a/FMView/main/Images/RoutineSelect.PNG" />

3. Use the alphabet buttons or type to filter by name.
4. Select the check boxes next to the routines you want to review.
5. Click **OK**. The selected routines are placed in the project items list.
6. Click a routine name in the list to open the routine viewer:

   <img alt="Routine source viewer" src="https://raw.githubusercontent.com/git-user-a/FMView/main/Images/Routine_Source.PNG" />

---

## Source Toolbar

<img alt="Source toolbar" src="https://raw.githubusercontent.com/git-user-a/FMView/main/Images/Source_Toolbar.PNG" />

The source toolbar is located at the top-right corner of the window. Most buttons act as toggles that enable or disable specific editor features. Buttons (from left to right):

| Button | Action |
|--------|--------|
| **Refresh** | Reloads the routine source from VistA |
| **Toggle Read-Only mode** | When active, text is not editable |
| **Save As** | Saves the source text to VistA |
| Show/Hide line numbers | Toggles line number display |
| Wrap mode On/Off | Toggles line wrapping |
| Enable use of tabs | Enables tab characters in the editor |
| Show/Hide outline panel | Toggles the outline panel |
| Show/Hide outline line numbers | Toggles line numbers in the outline panel |
| Select all | Selects all lines of the routine source |
| Copy | Copies selected lines to the clipboard |
| Paste | Pastes clipboard contents |
| Compare | Compares source code with another account |

> ⚠️ **Write Access**
>
> Saving routine source code to VistA requires the `/GW` startup switch. Without it, the **Save As** button is inactive.

---

## Navigating from Source Code

The popup menu allows you to quickly open files, routines, or globals referenced in the source code:

<img alt="Routine popup menu" src="https://raw.githubusercontent.com/git-user-a/FMView/main/Images/Routine_popup.PNG" />

To open a view for a referenced item, select its name in the source code, right-click to open the popup menu, and select one of the **Find** commands.

---

## Comparing Routines Between Accounts

Start comparing routines by clicking the **Compare** button (located at the right end of the toolbar).

The **Select Data Source** dialog opens to let you choose the account (and routine) to compare against:

<img alt="Select data source dialog" src="https://raw.githubusercontent.com/git-user-a/FMView/main/Images/SelectDataSource.PNG" />

The source list includes all accounts currently open in the application. It may also include a reference to the *VIVIAN* location.

To select an account, double-click its name (or select the name and click **OK**). Once an account is selected, it will be used to retrieve the routine source code for comparison. To skip the selection dialog and reuse the last selected account, hold **Shift** while clicking the **Compare** button.

<img alt="Compare source view" src="https://raw.githubusercontent.com/git-user-a/FMView/main/Images/Compare_Source.PNG" />

---

## Compare Window Layout

The Compare window includes:

- Main menu
- Toolbar
- Source map
- Comparison grid
- Status bar

The main menu and toolbar provide access to comparison actions and review options. Toolbar buttons are supplied with tooltips.

The source map is aligned to the left side of the comparison grid. It represents the complete routine text and highlights locations where the code differs. The colors used in both the map and the comparison grid can be customized.

<img alt="Compare setup" src="https://raw.githubusercontent.com/git-user-a/FMView/main/Images/Compare_Setup1.PNG" />

---

[← FMFile View](FMFile-View) | [Home](Home) | [Next: RPC View →](RPC-View)

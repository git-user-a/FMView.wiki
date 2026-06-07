# 7. Routines View

[← Home](Home)

---

## Opening the Routines Viewer

1. Click the **Routine** button on the Account toolbar.
<p align=center>
<img width="1141" height="42" alt="AccountToolBar" src="https://github.com/user-attachments/assets/2615332b-c7e5-431d-ac3b-a7b79c029614" />
</P>

2. The routine selection dialog opens:
<p align=center>
<img width="774" height="478" alt="RoutineSelect" src="https://github.com/user-attachments/assets/0f222b70-8a04-486f-b1f1-4767455a2542" />
</p>

3. Use the alphabet buttons or type to filter by name.

4. Select the check boxes next to the routines you want to review.

5. Click **OK**. The selected routines are placed in the project items list.

6. Click a routine name in the list to open the routine viewer:
<p align=center>
<img width="794" height="660" alt="Routine_Source" src="https://github.com/user-attachments/assets/522f979c-dab4-441d-b4b9-138105415f3d" />
</p>
---

## Source Toolbar
<p align=center>
<img width="321" height="22" alt="Source_Toolbar" src="https://github.com/user-attachments/assets/fc9cfbed-00b3-4103-a39c-19a346e86fff" />
</p>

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
<p align=center>
<img width="558" height="306" alt="Routine_popup" src="https://github.com/user-attachments/assets/8b4e7e59-b1ab-4185-ae03-3e2fc6b91f33" />
</p>

To open a view for a referenced item, select its name in the source code, right-click to open the popup menu, and select one of the **Find** commands.

---

## Comparing Routines Between Accounts

Start comparing routines by clicking the **Compare** button (located at the right end of the toolbar).

The **Select Data Source** dialog opens to let you choose the account (and routine) to compare against:
<p align=center>
<img width="553" height="402" alt="SelectDataSource" src="https://github.com/user-attachments/assets/caf461eb-3f33-4b5f-98e3-55e4068dac58" />
</p>

The source list includes all accounts currently open in the application. It may also include a reference to the *VIVIAN* location.

To select an account, double-click its name (or select the name and click **OK**). Once an account is selected, it will be used to retrieve the routine source code for comparison. To skip the selection dialog and reuse the last selected account, hold **Shift** while clicking the **Compare** button.
<p align=center>
<img width="1046" height="695" alt="Compare_Source" src="https://github.com/user-attachments/assets/9c4d619d-1c7a-43f0-b363-16e4f2019058" />
</p>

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
<p align=center>
<img width="1044" height="694" alt="Compare_Setup1" src="https://github.com/user-attachments/assets/e1af6854-181f-42ca-9826-6815de38c52f" />
</p>
---

[← FMFile View](FMFile-View) | [Home](Home) | [Next: RPC View →](RPC-View)

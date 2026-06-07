# 13. Configuration and Preferences

[← Home](Home)

---

## Configuration File

The configuration file stores connection parameters, open window descriptions, user comments, interface preferences, and more. By default it is located at:

```
%APPDATA%\Roaming\FMView\
```

To specify an alternative location, use the `/config` startup parameter:

```
/config=MyConfig.cfg
```

---

## Master Password

The configuration file may contain Access/Verify codes stored in encrypted format. Encryption and decryption use the master password. If no password is provided, a default decryption method is applied.

> ⚠️ **Warning**
>
> There is no password validation. If the wrong password is entered, the decrypted Access/Verify codes will not work and connections will fail without an explicit error message.

Use the **Enter Master Password** dialog to set the password:

<p align=center>
<img width="371" height="155" alt="MasterPassword" src="https://github.com/user-attachments/assets/21a921f0-3a46-4de5-8299-8f62da2a4f50" />
</p>

> ⚠️ **Security Note**
>
> Supplying the master password as a startup parameter (`/MPASS=`) is possible but not recommended, as it may be visible in system process listings or shortcut properties.

---

## Preferences Dialog

To open the Preferences dialog, click the Preferences button:

<p align=center>
<img width="83" height="46" alt="PreferencesButton" src="https://github.com/user-attachments/assets/988b6e41-5039-4e6e-a540-8d0a044bf663" />
</p>

<p align=center>
<img width="319" height="554" alt="preferences" src="https://github.com/user-attachments/assets/66cebce4-69f0-401a-ac7e-8b8ac675f73a" />
</p>
### Security

- Set the master password

### Autosave

- Set the autosave interval (see [Autosave](#autosave) below)

### Interface

- Use a custom main menu instead of the traditional menu bar
- Select the style for project item presentation — tree or tabs
- Select the color assigned to the project
- Align the project items list to the left or right of the window

### Connection

- Set the name of the application RPC (default: *ZZFMVIEW*)
- Copy *Access;Verify* codes to the clipboard
- Turn the RPC log On or Off (the log is *On* by default)

### Data Display

- Select whether the file description details area is visible by default
- Set the default number of global nodes returned per RPC call

> ℹ️ **Note**
>
> Most settings are also accessible from the Preferences menu without opening the full dialog.

---

## Preferences Menu

To open the Preferences menu, click the black triangle on the Preferences button:

<p align=center>
<img width="157" height="286" alt="PreferencesMenu" src="https://github.com/user-attachments/assets/c2fe7e54-e926-416a-8172-bbcfed76d0ea" />
</p>
The menu provides quick access to the most frequently used settings:

- Copy *Access;Verify* codes to the clipboard
- Turn the RPC log On or Off
- Set the name of the application RPC
- Select the color assigned to the project
- Select the style for project item presentation — tree or tabs
- Align the project items list to the left or right of the window
- Open or create a project notes window
- Open a project from a file
- Save project items to a file

---

## Autosave

Autosave protects your work by periodically saving the application configuration without user interaction. The autosave interval is specified in minutes. A save is triggered when no keyboard input or mouse clicks have been detected for the full interval.

1. Open the Preferences dialog.
2. Click the **Autosave Interval** button:
<p align=center>
<img width="285" height="34" alt="AutosaveIntervalButton" src="https://github.com/user-attachments/assets/cbb22b8a-9c46-4ba4-93a8-fe09a91c00e5" />
</p>

3. Enter the interval value in minutes and confirm:
<p align=center>
<img width="545" height="113" alt="AutosaveIntervalDialog" src="https://github.com/user-attachments/assets/18bfbded-3963-43fb-92ad-e7eaff773c2e" />
</p>

The default interval is **30 minutes**.

---

## Startup Parameters

The following parameters can be passed to the application executable, for example via a shortcut's *Target* field:

| Parameter | Description | Example |
|-----------|-------------|---------|
| `/config=` | Specifies an alternative path for the configuration file. | `/config=C:\MyConfig.cfg` |
| `/MPASS=` | Supplies the master password at startup. **Not recommended** — the value may be visible in process listings or shortcut properties. | `/MPASS=MySecretPass` |
| `/NOPASSWORD` | Forces use of the default decryption without prompting for a master password. | `/NOPASSWORD` |
| `/GW` | Enables saving changes to routine source code back to VistA. Without this switch, the **Save As** button in the Routine viewer is inactive. | `/GW` |

> ⚠️ **Write Access Warning**
>
> The `/GW` switch grants the ability to overwrite routine source code on the VistA server. Use it only on non-production accounts unless you are intentionally making server-side changes.

---

## Tips

- **Ctrl+** and **Ctrl−** increase and decrease the font size in all windows.
- Double-clicking the **Caption** field in the Account List dialog populates all fields with the default connection parameters.
- The **Gear** button opens the panel configuration dialog, which contains parameters for the RPCs *DDR LISTER* and *DDR FINDER* used to retrieve panel data.
- The **Menu** button opens the quick search panel.

---

[← Parameters File](Parameters-File) | [Home](Home) | [Next: Custom RPC →](Custom-RPC)

# 2. Quick Start

[← Home](Home)

---

## Installation

1. Place the application executable in a folder to which you have write access.
2. Create a desktop shortcut if you need to pass custom startup parameters.
3. Register the [custom RPC](Custom-RPC) (`ZZFMVIEW`) on each target VistA account before connecting.

> ℹ️ **Note**
>
> The application does not require a formal installer. The executable is self-contained, and the configuration file is created automatically on first run.

---

## First Start

Start the application by clicking its executable or shortcut in Windows Explorer.

At startup, the application loads data from the configuration file, which stores connection parameters, open window descriptions, user comments, interface preferences, and more.

The very first time the application is launched, no configuration file exists, and the user is prompted to enter VistA connection parameters in the **VistA Account List** dialog.

<img alt="VistA Account List dialog" src="https://raw.githubusercontent.com/git-user-a/FMView/main/Images/VistAAccountList.png" />

### Creating a Connection Record

1. Click the **New** button.
<p align=center>
<img width="466" height="401" alt="VistAAccountList" src="https://github.com/user-attachments/assets/c7de4e6a-9685-4ba8-ae35-d9cad45e194d" />
</p>
2. Fill in the connection record fields, replacing the default values:
<p align=center>
<img width="466" height="401" alt="VistAAccountListDefault" src="https://github.com/user-attachments/assets/350aaefb-58cc-4efd-802c-0a171e12c12c" />
</p>
   | Field | Description |
   |-------|-------------|
   | **Caption** | A descriptive name for this connection record. |
   | **Server** | The IP address or hostname of the VistA server. |
   | **Port** | The port number used by the VistA Broker service. |
   | **Access;Verify Codes** | The user's Access and Verify codes, separated by a semicolon (`;`). |
   | **RPC Name** | The name of the custom RPC (`ZZFMVIEW` by default). |
   | **Application Context** | The context in which the RPC is registered. |
   | **Hash** | The selected hash table. |

3. Click **OK** to save the record and close the dialog.

You can create multiple connection records for different VistA servers and switch between them using the drop-down list on the main toolbar. When finished adding records, click **OK**.

### Connecting to a Server

1. Select a connection record from the drop-down list on the main toolbar.
2. Click the **Connect** button.
3. Check the status bar for the connection result.

If the connection is successful, the toolbar buttons become active:
<p align=center>
<img width="1139" height="47" alt="ConnectionToolbar" src="https://github.com/user-attachments/assets/e86d891d-f4e6-4e74-959b-86dbe2593df2" />
</p>

### If the Connection Fails

A warning message is displayed and the toolbar buttons are disabled:

<img alt="Connection failed warning" src="https://raw.githubusercontent.com/git-user-a/FMView/main/Images/ConnectionFailed.png" />

<img alt="Disabled toolbar buttons" src="https://raw.githubusercontent.com/git-user-a/FMView/main/Images/ConnectionFailedToolbar.png" />

Click the **Connect** button to review the connection parameters and try again.

---

[← Overview](Overview) | [Home](Home) | [Next: Screen Layout →](Screen-Layout)

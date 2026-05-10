# 1. Overview

[← Home](Home)

---

## Application

FMView is a Windows application designed to simplify the review and interaction with various components of the Veterans Health Information Systems and Technology Architecture (VistA). With FMView, users can:

- [View](FMFile-View) the definitions and contents of FileMan files, including data dictionaries, file attributes, and data entries.
- [View](Routines-View) M routines.
- [View](Globals-View) VistA globals.
- [Execute and review the implementation](RPC-View) of remote procedures.

FMView requires the XWB and FMDC packages to be installed on the server, as well as a custom [RPC](Custom-RPC) (remote procedure call) to access file definitions and routine source code on VistA accounts. This application is designed to work with Caché and GT.M environments and to connect to VistA instances that use the hash tables *VistA*, *VistA Demo*, and *OSHERA*.

---

## System Requirements

| Component | Requirement |
|-----------|-------------|
| Operating System | Windows 7 or later (64-bit recommended) |
| Server packages | XWB (VistA Broker) and FMDC v1.0 installed on the VistA server |
| VistA environment | Caché or GT.M |
| Supported hash tables | *VistA*, *VistA Demo*, *OSHERA* |
| Custom RPC | `ZZFMVIEW` registered on the target VistA account (see [Custom RPC](Custom-RPC)) |
| Network | TCP/IP access to the VistA Broker port on the server |
| Disk space | Write access to the installation folder (for the configuration file) |

---

## Disclaimer

> ⚠️ **Important — Data Safety**
>
> This application enables users to view and modify data on both server and client machines. It is **not** intended to be a VistA data-editing tool, and improper use may cause data corruption or loss. Test the application on a **non-production database instance** first and verify compatibility with your server software version before accessing any critical data.

This application is provided **"AS IS" WITH NO WARRANTIES**. The author is not responsible for any data loss or damage that may occur as a result of using this application.

---

## Privacy Policy

The application does not collect any personal information from the user. It may create a log file that records connections to VistA accounts and RPC executions. This log file is stored on the local machine where the application is running.

By default, configuration information is saved in the user's `AppData\Roaming\FMView` folder.

---

## Implementation

FMView v.2.0 is built with Embarcadero Delphi 12 (Community Edition). VistA file data is accessed through the FileMan Delphi Components (FMDC v1.0) library. Information about VistA component definitions — file definitions, routine source code, and global contents — is provided by a custom [RPC](Custom-RPC). Communication with VistA servers is handled by a customized version of VistA Broker. The SynEdit and VirtualTree (TurboPack) packages are used for routine syntax highlighting and data presentation.

---

[← Home](Home) | [Next: Quick Start →](Quick-Start)

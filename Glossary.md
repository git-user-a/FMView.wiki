# 15. Glossary

[← Home](Home)

---

| Term | Definition |
|------|------------|
| **A/V Codes (Access/Verify Codes)** | The two-part credentials used to authenticate a user on a VistA system. The Access code identifies the user; the Verify code is the password. |
| **Caché** | An object database management system by InterSystems, one of the supported runtime environments for VistA. |
| **DD (Data Dictionary)** | The FileMan structure that defines the metadata for a VistA file: its fields, cross-references, identifiers, and other attributes. |
| **DIC** | The global (`^DIC`) that serves as the FileMan index of all files registered in a VistA account. |
| **FileMan** | The database management system built into VistA. FileMan stores all clinical and administrative data in a hierarchical structure of files and fields. |
| **FMDC (FileMan Delphi Components)** | A Delphi component library that provides programmatic access to FileMan data, used internally by FMView. |
| **Global** | A persistent, hierarchically addressed variable stored in the VistA database. Globals are the underlying storage mechanism for all FileMan data. |
| **GT.M** | An open-source M (MUMPS) runtime and database engine, one of the supported environments for VistA. |
| **Hash table** | A namespace identifier used to select the target VistA instance when connecting through VistA Broker. Common values are *VistA*, *VistA Demo*, and *OSHERA*. |
| **M (MUMPS)** | The programming language in which VistA applications and routines are written. |
| **RPC (Remote Procedure Call)** | A registered server-side routine that can be invoked by a client application over the network through VistA Broker. |
| **Routine** | A named M program stored on the VistA server. Routines implement application logic and are identified by their name in the `^ROUTINE` global. |
| **VistA** | Veterans Health Information Systems and Technology Architecture — the electronic health record and hospital information system used by the U.S. Department of Veterans Affairs. |
| **VistA Broker (XWB)** | The client-server communication layer for VistA. It allows desktop applications to call RPCs on a remote VistA server over TCP/IP. |
| **VIVIAN** | A public VistA reference source accessible through the comparison feature, allowing local routines to be compared against a known baseline. |
| **XWB** | See *VistA Broker*. |

---

[← Custom RPC](Custom-RPC) | [Home](Home)

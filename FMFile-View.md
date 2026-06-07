# 6. FMFile View

[← Home](Home)

---

## Selecting Files

1. 1. Click the **File** button on the Project toolbar.
1. <p align=center>
1. <img width="1141" height="42" alt="AccountToolBar" src="https://github.com/user-attachments/assets/a8c3bba5-e93c-4bc3-b49c-5b6dda9c043c" />
1. </p>

1. 2. The file search dialog opens, listing files registered in VistA file #1:
1. <p align=center>
1. <img width="767" height="474" alt="FileSelect" src="https://github.com/user-attachments/assets/690f977f-1257-41e7-9f5b-95e918a1df3e" />
1. </p>
1. 3. Search by file name or number, or use the alphabet buttons to navigate quickly.
1. 4. Select the check boxes next to the files you want to review.
1. 5. Click **OK**. The selected files are added to the project items list.

---

## FM Files Viewer

This viewer displays the following information for each file:

- File description (including field definitions)
- File data
- The global associated with the file
- Nodes of the DD and DIC globals related to the file
- Indexes defined for the file

Use the tabs at the bottom of the viewer to access the file description, data, data dictionary, and DIC entries.

---

## Description Tab

The file description is organized as a tree with the following sections:

<p align=center>
<img width="301" height="146" alt="FMFile_DescriptionSections" src="https://github.com/user-attachments/assets/776c01c4-e30d-4ee4-a029-ec701932091c" />
</p>

- **General description** — DIC data (version, identifiers, etc.)
- **Field definitions** — all fields, including multiple-value field structures
- **Traditional cross-references** — `^DD(#file, #field data)`
- **New-style cross-references** — data from INDEX file [#.11]
- **List of references** — references to this file from other files

A toolbar in the upper-right corner lets you expand and collapse tree nodes. Select a node to view its detailed description:

<p align=center>
<img width="815" height="724" alt="FMFile_Description" src="https://github.com/user-attachments/assets/f8d738e1-a7c6-4bbe-a65a-5df032c3515c" />
</p>
---

## Data Tab

Allows you to review file data in table format. Select fields from the list on the right side of the window. Word-processing and multiple-value fields are shown below the main table.
<p align=center>
<img width="983" height="717" alt="FMFile_DataTab" src="https://github.com/user-attachments/assets/73eb295e-dce5-439a-9b0b-6fdc17295aba" />
</p>
---

## DD, DIC, and GLOBAL Tabs

Provide quick access to the globals associated with the file.

---

## INDEXES Tab

Allows you to review cross-references defined for the file.

<p align=center>
<img width="970" height="726" alt="FMFile_INDEXES" src="https://github.com/user-attachments/assets/bf011b51-0727-4458-b68a-f11a95ae0da7" />
</p>
---

[← Globals View](Globals-View) | [Home](Home) | [Next: Routines View →](Routines-View)

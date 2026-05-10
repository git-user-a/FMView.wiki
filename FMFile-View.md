# 6. FMFile View

[← Home](Home)

---

## Selecting Files

1. Click the **File** button on the Project toolbar.
2. The file search dialog opens, listing files registered in VistA file #1:

   ![File search dialog](images/FileSelect.PNG)

3. Search by file name or number, or use the alphabet buttons to navigate quickly.
4. Select the check boxes next to the files you want to review.
5. Click **OK**. The selected files are added to the project items list.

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

![File description sections](images/FMFile_DescriptionSections.PNG)

- **General description** — DIC data (version, identifiers, etc.)
- **Field definitions** — all fields, including multiple-value field structures
- **Traditional cross-references** — `^DD(#file, #field data)`
- **New-style cross-references** — data from INDEX file [#.11]
- **List of references** — references to this file from other files

A toolbar in the upper-right corner lets you expand and collapse tree nodes. Select a node to view its detailed description:

![File description detail](images/FMFile_Description.PNG)

---

## Data Tab

Allows you to review file data in table format. Select fields from the list on the right side of the window. Word-processing and multiple-value fields are shown below the main table.

![File data tab](images/FMFile_DataTab.PNG)

---

## DD, DIC, and GLOBAL Tabs

Provide quick access to the globals associated with the file.

---

## INDEXES Tab

Allows you to review cross-references defined for the file.

![File indexes tab](images/FMFile_INDEXES.PNG)

---

[← Globals View](Globals-View) | [Home](Home) | [Next: Routines View →](Routines-View)

# 8. RPC View

[← Home](Home)

---

The RPC Viewer allows users to access, review, edit, and test RPCs.

1. Click the **RPC** button on the Account toolbar.
2. The RPC Selection dialog opens, listing RPCs registered in VistA file #8994:

   <img alt="RPC selection dialog" src="https://raw.githubusercontent.com/git-user-a/FMView/main/Images/RPC_Select.PNG" />

3. Type the beginning of the RPC name, or use the alphabet buttons to navigate.
4. Select one or more RPCs and click **OK**. The selected RPCs are added to the project items list and the RPC View window opens.

The RPC View window has four tabs:

| Tab | Description |
|-----|-------------|
| **Description** | Data from FM File #8994 and the list of contexts that use this RPC. |
| **Implementation** | Source code of the routine implementing the RPC. |
| **Execute** | Specify parameters and execute the selected RPC; results are shown here and copied to the RPC log. |
| **Debug** | Implementation and Execute views combined for easier debugging. |

---

## Description Tab

Displays RPC registration information from file #8994, plus a list of contexts in which the RPC is included.

<img alt="RPC description tab" src="https://raw.githubusercontent.com/git-user-a/FMView/main/Images/RPC_Description.PNG" />

---

## Implementation Tab

Displays the source code of the routine that implements the RPC.

<img alt="RPC implementation tab" src="https://raw.githubusercontent.com/git-user-a/FMView/main/Images/RPC_Implementation.PNG" />

---

## Execute Tab

Allows you to specify parameters and execute the selected RPC. Results are displayed on this tab and copied to the RPC log.

<img alt="RPC execute tab" src="https://raw.githubusercontent.com/git-user-a/FMView/main/Images/RPC_Execute.PNG" />

The initial parameter set is determined from the RPC definition in file #8994. If the definition contains no parameter information, you can add or remove parameters manually.

Supported parameter types: **Literal**, **List**, **Word processing**.

For list parameters, specify indexes using the format:

```
Name=Value
```

---

[← Routines View](Routines-View) | [Home](Home) | [Next: Event Log →](Event-Log)

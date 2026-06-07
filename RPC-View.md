# 8. RPC View

[← Home](Home)

---

The RPC Viewer allows users to access, review, edit, and test RPCs.

1. Click the **RPC** button on the Account toolbar.
<p align=center>
<img width="1141" height="42" alt="AccountToolBar" src="https://github.com/user-attachments/assets/a5d3e89a-9184-4768-8748-889734846087" />
</p>

2. The RPC Selection dialog opens, listing RPCs registered in VistA file #8994:
<p align=center>  
<img width="767" height="474" alt="RPC_Select" src="https://github.com/user-attachments/assets/a895a5eb-441a-41a8-be95-1ace8d4ed6b3" />
</p>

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

<p align=center>
<img width="750" height="525" alt="RPC_Description" src="https://github.com/user-attachments/assets/7f700587-ed1c-4afb-9b1f-2cb71baf09ba" />
</p>
---

## Implementation Tab

Displays the source code of the routine that implements the RPC.

<p align=center>
<img width="792" height="674" alt="RPC_Implementation" src="https://github.com/user-attachments/assets/4422e24d-c9f9-49cc-8362-c0456b8dbd35" />
</P>
---

## Execute Tab

Allows you to specify parameters and execute the selected RPC. Results are displayed on this tab and copied to the RPC log.
<p align=center>
<img width="736" height="478" alt="RPC_Execute" src="https://github.com/user-attachments/assets/53959c0e-4ac7-43e4-ae06-598e4f14b13c" />
</p>
The initial parameter set is determined from the RPC definition in file #8994. If the definition contains no parameter information, you can add or remove parameters manually.

Supported parameter types: **Literal**, **List**, **Word processing**.

For list parameters, specify indexes using the format:

```
Name=Value
```

---

[← Routines View](Routines-View) | [Home](Home) | [Next: Event Log →](Event-Log)

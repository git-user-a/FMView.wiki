# 14. Custom RPC

[← Home](Home)

---

## RPC Registration

The application uses a custom RPC to retrieve data from VistA. Sample source code for the implementing routine is included in the Git archive.

Example RPC registration details:

```
Properties
        .01      Name                      ZZFMVIEW
        .02      Tag                       RPC
        .03      Routine                   VWFMVIEW
        .04      Return Type               ARRAY
        .05      Availability              PUBLIC

Parameters Definition
        #    Name         Type         Length       Required
        ----------------------------------------------------
        1    OPTION       LITERAL      8            YES
        2    ARRAY        LIST         32000        NO
```

> ℹ️ **Note**
>
> The RPC must be registered in the **Application Context** that matches the value entered in the connection record. The RPC name can be customized in the Preferences dialog if `ZZFMVIEW` conflicts with an existing RPC on your system.

---

[← Configuration and Preferences](Configuration-and-Preferences) | [Home](Home) | [Next: Glossary →](Glossary)

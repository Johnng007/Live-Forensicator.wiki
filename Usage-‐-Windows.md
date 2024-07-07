# 👨‍💻 Malware Static Analysis

This feature aims to scan all Windows filesystems for specified executable extensions then calculates their file hashes and matches it to a database of malicious file hashes.

Because this process can take a while, a flag has been added to invoke it. Also, a basic executable list has been added to the Forensicator's `config.json` file.

```
  "windows_executables": [
    "vbscript",
    "vbs",
    "scr",
    "ps1",
    "mst",
    "msi",
    "lnk",
    "inf",
    "exe",
    "ex",
    "com",
    "cmd",
    "bin",
    "bat"
  ],
```

You can include additional executables:
`.wash, .wsf, .ws, .vbscript, .vbs, .vbe, .vb, .u3p, .shs, .shb, .sct, .scr, .rgs, .reg, .ps1, pif, .paf, .mst, .msp, .msi, .msc, .lnk, .jse, .job, .isu, .inx, .ins, .inf, .gadget, .exe, .ex, .cpl, .com, .cmd, .cab, .bin, .bat, .js`

**Performing Malware static analysis:**

`.\Forensicator.ps1 -malscan`

# 👨‍💻 Malicious Web Traffic Analysis

This feature looks at the browsing history of the Windows user and matches the visited URLs to a database of malicious URLs, the URL list is obtained from https://urlhaus.abuse.ch/downloads/text_recent/ and resides in the Forensicator-Share folder.
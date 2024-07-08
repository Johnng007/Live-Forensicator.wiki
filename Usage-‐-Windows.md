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

Forensicator extracts Browsing History from Chrome, Mozilla Firefox, Edge, and IE. These visited URLs are further matched to a list of reported malicious URLs to determine if any user visited any well-known malicious URL.

The URL list is obtained from https://urlhaus.abuse.ch/downloads/text_recent/ and resides in the Forensicator-Share folder.

We will keep updating this list regularly.

Below is an extract of a user's chrome Browsing History that has visited a malicious URL.

```
Name                           Value
----                           -----
Browser                        Firefox
DataType                       History
URL                            http://van.swpushroller.eu/ajai/wave.txt
IsMalicious                    True
User                           C:\Users\STOCKHOLM
LastVisitTime                  2024-07-07 23:40:55
```
Note: An extra text file is also created with a list of the malicious URLs only, for easy identification.
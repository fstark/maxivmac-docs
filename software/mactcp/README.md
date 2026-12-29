# TCP/IP: *MacTCP Programmer's Guide*

- [mactcp.pdf](mactcp.pdf): Apple's *MacTCP Programmer's Guide*, 1993 (91 pages). It covers MacTCP up to version 2.0.
- [mactcp.txt](mactcp.txt): its text, to search. One form feed per page.

How a program uses the MacTCP driver: UDP, TCP, and finding the address of a name.

This PDF isn't a scan, so its text is reliable. The number printed on a page is that of the PDF minus 5 to 7.

| | Line in the text | Page in the PDF |
|---|---|---|
| 2 The driver: `PBOpen` | 373 | 13 |
| Its version, with `Gestalt` | 474 | 15 |
| 3 UDP | 522 | 17 |
| `UDPCreate` | 634 | 21 |
| 4 TCP | 1085 | 34 |
| `TCPCreate` | 1356 | 41 |
| `TCPPassiveOpen` | 1567 | 46 |
| `TCPActiveOpen` | 1688 | 49 |
| `TCPSend` | 1728 | 50 |
| `TCPNoCopyRcv` | 1787 | 52 |
| `TCPClose` | 1981 | 57 |
| `TCPAbort` | 2019 | 58 |
| `TCPStatus` | 2034 | 59 |
| 5 Names and addresses | 2446 | 70 |
| 6 Result codes, `GetMyIPAddr`, ICMP echo | 2823 | 82 |
| Appendix: the numbers of the commands and events | 3123 | 90 |

It belongs to Apple.

# Documentation for maxivmac

Books and manuals on the classic Macs, used to write [maxivmac](https://github.com/fstark/maxivmac). They are here because
the scans are large, and would slow down every clone of the emulator.

| Hardware | What it is for |
|---|---|
| [M68000 Family Programmer's Reference Manual](hardware/m68000-family/README.md), Motorola, 1992 | What each instruction does, from the 68000 to the 68040, FPU and MMU included |
| [MC68000](hardware/mc68000/README.md), Motorola, 1993 and 1983 | The CPU of the 128K to the Classic: exceptions, bus, execution times |
| [MC68020](hardware/mc68020/README.md), Motorola, 1984 | The CPU of the Mac II: exceptions, cache, coprocessors, execution times |
| [MC68030](hardware/mc68030/README.md), Motorola, 1990 | The CPU of the IIx, IIcx and SE/30: MMU, caches, exceptions |
| [MC68881 and MC68882](hardware/mc68881/README.md), Motorola, 1987 | The FPU of the Mac II |
| [W65C22](hardware/w65c22/README.md), WDC, 2010 | The VIA |
| [Designing Cards and Drivers for the Macintosh Family](hardware/designing-cards/README.md), Apple, 1992 | NuBus cards: addresses, declaration ROM, video drivers |
| [AppleCD SC](hardware/applecd-sc/README.md), Sony, 1987 | The ROM of Apple's first CD-ROM drive, with notes on its code |

| Software | What it is for |
|---|---|
| [Programmer's Guide to MultiFinder](software/multifinder/README.md), Apple, 1988 | How applications share the Mac before System 7: events, memory, background tasks |
| [MacTCP Programmer's Guide](software/mactcp/README.md), Apple, 1993 | The driver for TCP/IP: UDP, TCP, names |

Apple's technical documentation of the 128K to the Mac II is in
[macdocs](https://github.com/fstark/maxivmac/tree/master/macdocs), in the repo of maxivmac.

## Use it

Clone it next to maxivmac:

    cd ~/Development
    git clone https://github.com/fstark/maxivmac-docs.git

Then search the text of all the books:

    grep -rn --include='*.txt' "sRsrcFlags" maxivmac-docs

## Add a book

Each book has its own folder, in `hardware` or `software`, with everything about it:

- **The scan**, as a PDF of less than 100 MB, GitHub's limit for one file.
- **Its text**, as a `.txt` with one form feed per page, so that a line of the text leads to a page of the scan.
- **`README.md`**: the title, edition and origin, how reliable the text is, and an index of the useful parts, with their line
  in the text and page in the PDF.

Then add it to the table above, and to `macdocs/INDEX.md` in maxivmac.

The books belong to their publishers.

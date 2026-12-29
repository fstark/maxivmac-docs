# Documentation for maxivmac

Books and manuals on the classic Macs, used to write [maxivmac](https://github.com/fstark/maxivmac). They are here because
the scans are large, and would slow down every clone of the emulator.

| Book | What it is for |
|---|---|
| [Designing Cards and Drivers for the Macintosh Family](hardware/designing-cards/README.md), Apple, 1992 | NuBus cards: addresses, declaration ROM, video drivers |

The chip manuals and Apple's technical documentation are still in
[macdocs](https://github.com/fstark/maxivmac/tree/master/macdocs), in the repo of maxivmac.

## Use it

Clone it next to maxivmac:

    cd ~/Development
    git clone https://github.com/fstark/maxivmac-docs.git

Then search the text of all the books:

    grep -rn --include='*.txt' "sRsrcFlags" maxivmac-docs

## Add a book

Each book has its own folder, with everything about it:

- **The scan**, as a PDF of less than 100 MB, GitHub's limit for one file.
- **Its text**, as a `.txt` with one form feed per page, so that a line of the text leads to a page of the scan.
- **`README.md`**: the title, edition and origin, how reliable the text is, and an index of the useful parts, with their line
  in the text and page in the PDF.

Then add it to the table above, and to `macdocs/INDEX.md` in maxivmac.

The books belong to their publishers.

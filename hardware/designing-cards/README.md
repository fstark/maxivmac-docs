# Cards for the Mac II and later: *Designing Cards and Drivers*

- [designing-cards.pdf](designing-cards.pdf): Apple's *Designing Cards and Drivers for the Macintosh Family*, third edition,
  1992 (673 scanned pages), from
  [vintageapple.org](https://www.vintageapple.org/inside_o/pdf/Designing_Cards_and_Drivers_for_the_Macintosh_Family_3rd_Edition_1992.pdf).
- [designing-cards.txt](designing-cards.txt): its text, to search. One form feed per page.

It belongs to Apple. Our [video card](https://github.com/fstark/maxivmac/blob/master/docs/features/VIDEO.md) follows it.

**Check addresses and tables in the PDF.** The text comes from character recognition: `$Fs00 0000` can be `$FsOO 0000`,
and a hyphen is often lost. The number printed on a page is that of the PDF minus 41.

| | Line in the text | Page in the PDF |
|---|---|---|
| 7 NuBus address space | 7427 | 173 |
| Table 7-2: what the Mac makes of a 24-bit address | 7535 | 175 |
| Table 8-3: the entries of an sResource | 8855 | 205 |
| `sRsrcFlags`: open at startup, 32-bit base address | 9056 | 210 |
| `MinorBaseOS`: where the card's memory is | 9099 | 211 |
| The 6 bytes of PRAM of each slot | 9363 | 217 |
| `SecondaryInit` | 9491 | 220 |
| Video cards: direct colors, 32-bit addresses | 9653 | 224 |
| Table 9-2: the video parameters of a mode | 10367 | 243 |
| Calls to a video driver | 10762 | 252 |
| 11 Apple's own video card for the Mac II | 12247 | 287 |
| B The ROM of a video card, as an example | 24004 | 580 |
| C The driver of a video card, as an example | 25232 | 604 |

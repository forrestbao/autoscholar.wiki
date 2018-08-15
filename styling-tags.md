Styling tags
============

This document summarizes the *usage* and *meaning* of four kinds of
styling tags in scientific papers, with a focus on *different
publishers*:

- bold (`<strong>`, `<b>`)
- italic (`<i>`, `<em>`)
- superscript (`<sup>`)
- subscript (`<sub>`)

An overview of counts of tags are summarized in the following table.

| Publisher          | # i  | # b | # sup | # sub |
|--------------------|------|-----|-------|-------|
| Elsevier           | 2547 | 8   | 297   | 358   |
| Nature             | 557  | 68  | 32    | 346   |
| Springer           | 528  | 0   | 51    | 69    |
| ASM                | 334  | 0   | 48    | 177   |
| Biomedical Central | 212  | 0   | 1     | 14    |
| NIH PubMed         | 182  | 0   | 78    | 24    |
| Wiley              | 780  | 10  | 46    | 186   |
| EMBO               | 101  | 5   | 2     | 25    |

Conclusions (tl;dr):

1. bold is not a good feature for all the publishers, thus it is safe
   to ignore in feature vector
2. italic styling are consistent within all publishers, and tends to
   emphasize domain specific words
3. subscript and superscript are very similar: most are numbers, some
   are alphabets and words. They are used to denote scientific
   notations.
   - notebly, superscript uses +/-/+1/-1 extensively, while subscript
     does not

## detailed case study

Top 5 common italic with their counts. We can see they are pretty
consistent, and seems to italize the special words in the domain.


| Publisher          | # i  | top common          | 2                  | 3                  | 4                    | 5                  |
|--------------------|------|---------------------|--------------------|--------------------|----------------------|--------------------|
| Elsevier           | 2547 | S. cerevisiae (166) | E. coli (119)      | GPD1 (71)          | gpp1 (46)            | acl (44)           |
| Nature             | 557  | E. coli (91)        | A. annua (26)      | rfp (24)           | ADS (18)             | S. cerevisiae (17) |
| Springer           | 528  | E. coli (70)        | prpE (47)          | ade3 (41)          | bna2 (23)            | S. cerevisiae (20) |
| ASM                | 334  | E. coli (47)        | hycA (28)          | fhlA (28)          | C. beijerinckii (16) | adh (12)           |
| Biomedical Central | 212  | ILV1 (60)           | kAI (27)           | S. cerevisiae (16) | ALD6 (9)             | MAE1 (9)           |
| NIH PubMed         | 182  | tpi1 (51)           | S. cerevisiae (26) | nde1 (24)          | nde2 (24)            | gut2 (22)          |
| Wiley              | 780  | S. cerevisiae (80)  | gapN (48)          | E. coli (37)       | pgi (36)             | zwf (36)           |
| EMBO               | 101  | E. coli (12)        | in silico (9)      | ppc (9)            | thrA (5)             | iclR (4)           |

Bold and their counts. It is easy to see that they makes no
sense. Almost all of them are used as enumeration index. Thus, it is
safe to ignore them.

| Publisher | # b | top common |        |             |                | other   |
|-----------|-----|------------|--------|-------------|----------------|---------|
| Elsevier  | 8   | a (5)      | , (1)  | ATG (1)     | TCA (1)        |         |
| Nature    | 68  | a (18)     | b (18) | c (14)      | d (6)          | x,e,y   |
| Wiley     | 10  | A (2)      | B (2)  | top row (1) | bottom row (1) | a,b,c,C |
| EMBO      | 5   | A (2)      | B (2)  | C (1)       |                |         |


Superscript. Most of them are numbers. Some are alphabets. Very rare
words. Seems to be consistent.

| Publisher          | # sup | top common |          |         |           |           | Other          |
|--------------------|-------|------------|----------|---------|-----------|-----------|----------------|
| Elsevier           | 297   | −1 (127)   | + (90)   | − (20)  | R (10)    | L641P (7) | 8 ,2,−,2+,*    |
| Nature             | 32    | -1 (10)    | ts2 (7)  | 3 (6)   | −1 (2)    | 1 (2)     | 13, ts2, kt, R |
| Springer           | 51    | −1 (41)    | a (4)    | r (2)   | +  (1)    | + (1)     | 6, R           |
| ASM                | 48    | −1 (38)    | 2 (4)    | a (3)   | q (1)     | + (1)     | a (1)          |
| Biomedical Central | 1     | + (1)      |          |         |           |           |                |
| NIH PubMed         | 78    | −1 (65)    | + (6)    | a (4)   | a (2)     | R (1)     |                |
| Wiley              | 46    | −1 (18)    | + (9)    | Glc (6) | L641P (6) | r (2)     | 2−, 7, c       |
| EMBO               | 2     | C1034T (1) | −ΔΔC (1) |         |           |           |                |

Subscript. The story is very similar to superscript: most numbers,
some alphabets and words.

| Publisher          | # sub | top common |          |         |         |          |          |             |           |             | other                                   |
|--------------------|-------|------------|----------|---------|---------|----------|----------|-------------|-----------|-------------|-----------------------------------------|
| Elsevier           | 358   | 2 (107)    | 600 (56) | 4 (34)  | T7 (16) | m (15)   | srf (14) | FBA1 (13)   | CYC1 (12) | 600 nm (11) |                                         |
| Nature             | 346   | 2 (88)     | 1 (58)   | 4 (31)  | 0 (27)  | BAD (14) | 600 (13) | lacUV5 (11) | FL3 (9)   |             | AR, d, TET, R, FL2                      |
| Springer           | 69    | GPD (15)   | TEF (10) | CIT (8) | CLB (8) | 3 (5)    |          |             |           |             | 610, Zm, 600, CYC                       |
| ASM                | 177   | 2 (64)     | 4 (53)   | L (11)  | 1 (11)  | 610 (7)  | 3 (6)    | ETOH (4)    |           |             | 600, sugars, 7, max, ETOH/sugars        |
| Biomedical Central | 14    | 600 (14)   |          |         |         |          |          |             |           |             |                                         |
| NIH PubMed         | 24    | 2 (10)     | 4 (8)    | 660 (6) |         |          |          |             |           |             |                                         |
| Wiley              | 186   | 2 (36)     | 4 (21)   | 8 (16)  | 6 (11)  | 10 (10)  | 16 (10)  | 600 (7)     |           |             | 14, 12, 3, SX, 0, 18, PGK1, max, 600 nm |
| EMBO               | 25    | 4 (9)      | 2 (9)    | 600 (6) | 3 (1)   |          |          |             |           |             |                                         |


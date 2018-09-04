# Styling tags

This section summarizes the *usage* and *meaning* of four kinds of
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

The use-case of italic, subscript and superscripts are described in
detail in [[Feature Engineering|Feature Engineering]].

## Bold

The following table summarizes top bold usage and their counts.
Almost all of them are used as enumeration index. We are not using
them in feature engineering.


| Publisher | # b | top common |        |             |                | other   |
|-----------|-----|------------|--------|-------------|----------------|---------|
| Elsevier  | 8   | a (5)      | , (1)  | ATG (1)     | TCA (1)        |         |
| Nature    | 68  | a (18)     | b (18) | c (14)      | d (6)          | x,e,y   |
| Wiley     | 10  | A (2)      | B (2)  | top row (1) | bottom row (1) | a,b,c,C |
| EMBO      | 5   | A (2)      | B (2)  | C (1)       |                |         |


## Italic

Top 5 common italic with their counts. We can see they are
consistently used on scitific terms.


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

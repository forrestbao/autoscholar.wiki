# Overview

This document describes the preprocssing. Roughly we start from a
highlighted paper in mendeley software, and perform the following
steps.

1. Download htmls from publishers' website
(`full_text_html_extract.py`).  We download htmls from publishers'
website. These webpages contains a lot of mess, the styling amoung
diferent publishers are inconsistent. Thus, we clean them up by
extracting relevant HTML sections.

2. Get highlights from pdf (`mendeley/highlight_extract`). From
mendeley database, we extract the highlights by converting pdf into
html, and put `<hl>` tags around corresponding sentences.

3. Align highlights (`hl_fulltext_align.py`). The downloaded
(extracted) htmls are more precise than those extracted from pdfs,
thus we want to align the highlights (`<hl>` tags) onto the extracted
htmls , and produce the *aligned htmls*.

4. Generate CSV containing sentences and labels (`gen_data.py`). We do
the preprocessing process of the aligned htmls, and produce csv files
containing sentences and their labels, 0 for highlight and 1 for not.

Step 4 involves several steps, documenting in next section

## clean up certain strings
  - unicode to corrsponding ASCII
    - quotation ’ to '
    - dash
    - underline
    - Δ δ add space to seperate from the rest
    - unit convertion: Δ to delta
  - punctuations other than period
  - °C" to "CELSIUS"
  - E. coli, which is bad for segmentation
  - brackets

Finally do some common cleanup:
- remove stop words
- normalization, including lemmatization, removing punctuation, unit convertion

Citations:

```
(Atsumi et al. ; Curran and Alper ; Keasling ; Schirmer et al. )
in 2004 (Werpy and Petersen )
(Bonnarme et al. )
(Okabe et al. ; Tate ; Tsai et al. )
(Alper et al. ; Blazeck and Alper ; Lee et al. ; Lerman et al. )
(Blazeck et al. ; Karim et al. ; Mumberg et al. )
```

Equations

```
OD<sub>600</sub> = 6.0
(initial OD<sub>600</sub> = 6.0)

<i>blue. PYC</i> = pyruvate
carboxylase, <i>CIT</i> = citrate synthase, <i>ACO</i> = aconitase,
and <i>CAD</i> = <i>cis</i>-aconitic acid decarboxylase
```

More Equation examples:

```
a=bcd
buffer (pH = 2.0) to acetonitrile
an initial OD600 = 6.0 increased
producing 0.27 ± 0.01 and 0.02 ± 0.01 g/g glc
estimated from the OD550 value (OD 1 = 333 mg cdw l−1)
Carbon distribution (%) = product-carbon moles/substrate-carbon moles × 100.
of GBDxSH3yPDZz where x = 1 and
replica plated on YPD+0.2 g l−1 G418, SD supplemented
the gene (from −73 to +1684) was amplified
was obtained from diploid HC16×HC30
filtering criteria (ratio > 1.5 or<−1.5, and p value <0.05), a total of 384 differentially
Values of yield are the mean±standard deviation from four independent experiments. nd=not determined.
The values are the mean±SD of three independent experiments. G6PD=glucose-6-P dehydrogenase; PGI=glucose-6-phosphate isomerase; GPD =glycerol-3-P dehydrogenase; GPP=glycerol-3-P phosphatase; GDH=NAD+ or NADP-dependent glycerol dehydrogenase; ADH=alcohol dehydrogenase; ALD=acetaldehyde dehydrogenase. nd=not determined; bd=below detection.
AC (adenylate charge)=(ATP+12 ADP)/AMP+ADP+ATP. nd: not determined.
the following order: ethanol>propanol>isopropanol>butanol>isobutanol.
titer of 37.16±0.43 mg/L (98% specificity) and
biological replicates±standard deviation (n=3) after 96 h
protein expressed by pTaFAR plasmid; TaFAR+ACC1
bootstrapping from ten replicates with sample size N = 2 × 103
production, taken as αrel = NFAEE, DSRS/NFAEE, const,
parameter inputs, x = [x1, x2, ..., xn], affect system outputs, y(x) = [y1(x), y2(x), ..., yn(x)], where y(x) corresponds
```

  
## Remove html tags

The purpose is to leave only raw strings for regexp feature
extraction. First of all, we unify html tags. unify `<strong>` to
`<b>`, and `<em>` to `<i>`. The `<br/>` tag should be removed and
taken as sentence break. Other tags are discussed in the next
subsections.
   
### `<i>` and `<b>` tags

`<i>` and `<b>` should be removed, and introduce a magic string
(e.g. iiii for `<i>`), and insert it **right before** the opening
tag. We want the number of such tags, **for each sentence**.

However, there are chances that the styling tag covers part of a
word. In such case, the magic string should be inserted at the first
space ahead of the whole word. For example:

```
<i>cis</i>-aconitic decarboxylase gene
10,000×<i>g</i>
P<sub><i>HXT7</i></sub>
P<sub><i>TEF1</i></sub>‐P<sub><i>PGK1</i></sub>
<i>Mfe</i>I site
<i>Aat</i>II
<i>his3</i>Δ<i>1</i>
<i>his3</i>Δ<i>1</i>
<i>Kpn</i>2I
<i>Mfe</i>I
<i>Asc</i>I
pCIChE‐KK004‐<i>GAPN</i>
<i>Y</i><sub>sPHB</sub>
non‐<i>gapN</i>
<i>gapN</i>
(<i>n</i> ≥ 3)
<i>P</i>‐value
(<i>n</i> ≥ 3)
<i>r</i><sub>p</sub> = <i>µ</i><sub>max</sub><i>Y</i><sub>sp</sub>/<i>Y</i><sub>sx</sub>. <i>r</i><sub>EtOH</sub>
<i>r</i><sub>PHB_EtOH</sub>
<i>Y<sub>SX</sub></i>
<i>Y<sub>XFar</sub></i>
pBAD-<i>prpE</i>
<i>trans</i>-2-pentenoate
<i>ARO10</i>‐ORF
(Brat <i>et al</i>., )
<i>ILV2Δ N54</i>,<i> ILV5Δ N48</i>
pLR-<i>rfp</i>
YPH499Δ<i>ILV1</i>-<i>kAI</i>-<i>PMsM</i>
∆<i>ade3</i> ∆<i>bna2</i> ∆<i>tes1</i>
<i>CAD1</i>
wt-<em>acl</em>
Δ<em>idh1/2</em>-<em>acl</em>
<em>n</em>-butanol
```

The <i> tags often overlap with other tags such as `<sub>` `<sup>`, or
overlap with other features such as `Dash-Connected-Words`. Thus,
removing the `<i>` tags and replacing with a magic string for counting
will not only retain both features, but also avoid one affecting the
other.

### `<sup>` and `<sub>` tags

`<sup>` and `<sub>` should not be removed. This is because merely
calculating the number of superscript and subscript is not very
meaningful. We are more intereted in whether this is part of a
*Chemical formula*, a unit, etc. Also, such <sup> <sub> contents are
typically, if not always, short, and contains no space, thus can be
easily segmented. We need to remember to add this into consideration
in regexp feature engineering.

We will discuss more details with examples in [feature engineering
document](Feature-Engineering.md).

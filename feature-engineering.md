# Introduction
This writing documents the feature engineering details with examples.

# General Problems

- Whether to remove the words after extracting the feature
- or retain both, and do feature selection later on
- the same word, sometimes it italic, sometimes not
- multiple features: sometimes a word satisfies multiple features. In
  this case, it should be counted for all of them. E.g. if italic, the
  italic should be considered in the regexp when counting
  dashed-words,

```
∆<i>ade3</i> ∆<i>bna2</i> ∆<i>tes1</i>
<i>CAD1</i>
wt-<em>acl</em>
Δ<em>idh1/2</em>-<em>acl</em>
<em>n</em>-butanol
```

- segmentation: some phrase cannot break, otherwise the meaning is
  changed. E.g. et al. Sometime is matters less: e.g. "petrochemical
  replacement"


# Clean up
Authors:
```
(Atsumi et al. ; Curran and Alper ; Keasling ; Schirmer et al. )

in 2004 (Werpy and Petersen )

(Bonnarme et al. )

(Okabe et al. ; Tate ; Tsai et al. )
(Alper et al. ; Blazeck and Alper ; Lee et al. ; Lerman et al. )
(Blazeck et al. ; Karim et al. ; Mumberg et al. )
```

# Equation

```
OD<sub>600</sub> = 6.0
(initial OD<sub>600</sub> = 6.0)

<i>blue. PYC</i> = pyruvate
carboxylase, <i>CIT</i> = citrate synthase, <i>ACO</i> = aconitase,
and <i>CAD</i> = <i>cis</i>-aconitic acid decarboxylase
```

More examples:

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

| Publisher          | # sub | top common |          |         |         |          |          |             | other                                   |
|--------------------|-------|------------|----------|---------|---------|----------|----------|-------------|-----------------------------------------|
| Elsevier           | 358   | 2 (107)    | 600 (56) | 4 (34)  | T7 (16) | m (15)   | srf (14) | FBA1 (13)   | CYC1 (12),600 nm (11)                   |
| Nature             | 346   | 2 (88)     | 1 (58)   | 4 (31)  | 0 (27)  | BAD (14) | 600 (13) | lacUV5 (11) | FL3 (9), AR, d, TET, R, FL2             |
| Springer           | 69    | GPD (15)   | TEF (10) | CIT (8) | CLB (8) | 3 (5)    |          |             | 610, Zm, 600, CYC                       |
| ASM                | 177   | 2 (64)     | 4 (53)   | L (11)  | 1 (11)  | 610 (7)  | 3 (6)    | ETOH (4)    | 600, sugars, 7, max, ETOH/sugars        |
| Biomedical Central | 14    | 600 (14)   |          |         |         |          |          |             |                                         |
| NIH PubMed         | 24    | 2 (10)     | 4 (8)    | 660 (6) |         |          |          |             |                                         |
| Wiley              | 186   | 2 (36)     | 4 (21)   | 8 (16)  | 6 (11)  | 10 (10)  | 16 (10)  | 600 (7)     | 14, 12, 3, SX, 0, 18, PGK1, max, 600 nm |
| EMBO               | 25    | 4 (9)      | 2 (9)    | 600 (6) | 3 (1)   |          |          |             |                                         |


# Features

## Italic
italicizing part of word:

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
```

## subscript/superscript

Subscript.  Note that the subscript seems always appear with dashed
special words

```
p416-UAS<sub>TEF</sub>-UAS<sub>CIT</sub>-UAS<sub>CLB</sub>-Gpd
P<sub>GPD</sub>-CAD
P<sub>GPD</sub>
p416-UAS<sub>TEF</sub>-UAS<sub>CIT</sub>-UAS<sub>CLB</sub>-Gpd-CAD
OD<sub>550</sub>
(<em>teII</em><sub><em>srf</em></sub>)
<sub>ETOH/sugars</sub>
(<em>μ</em><sub>max</sub>)
(P<sub><em>FBA1</em></sub>-<em>noxE</em>-T<sub><em>FBA1</em></sub>)
```

chemical: =letter + <sub>\d</sub>=

```
(NH<sub>4</sub>)<sub>2</sub>SO<sub>4</sub>, 7.5 g; KH<sub>2</sub>PO<sub>4</sub>, 14.4 g;
ZnSO<sub>4</sub>·7H<sub>2</sub>O, 0.45 g;
H<sub>2</sub>SO<sub>4</sub>
(NH<sub>4</sub>)<sub>2</sub>SO<sub>4</sub>
7H<sub>2</sub>O
CO<sub>2</sub>
NaH<sub>2</sub>PO<sub>4</sub>
P<sub><em>TEF1</em></sub>
C<sub>16:1</sub>
Na<sub>2</sub>HPO<sub>4</sub>
C<sub>16</sub>
Na<sub>2</sub>MoO<sub>4</sub>·2H<sub>2</sub>O, 2.0;
CuSO<sub>4</sub>
MgSO<sub>4 </sub>
```

superscript

```
<i>MATa SUC2 MAL2</i>‐<i>8</i><sup>c</sup> <i>ura3</i>–<i>52 his3‐</i>Δ<i>1</i>
Acs<sup>L641P</sup>
<i>neo</i><sup><i>r</i></sup>
<i>neo</i><sup>r</sup>
Acs<sup>L641P</sup>
kan<sup>r</sup>
(e14<sup>−</sup>(McrA<sup>−</sup>), <em>recA</em>1, <em>endA</em>1,
<i>y</i> = <i>y</i><sub><i>0</i></sub>e<sup>(<i>kt</i>)</sup>
```

superscript (number)

```
∼10<sup>6</sup>-fold
22 nmol/10<sup>8</sup>
120–150 μg/10<sup>8</sup>
1×10<sup>7</sup> cells/ml
1 lb/in<sup>2</sup>
```

superscript (+)

```
kanMX<sup>+</sup>
NADP<sup>+</sup>‐dependent
NADP<sup>+</sup>
NADPH/NADP<sup>+</sup>
(10 mM K<sup>+</sup>–HEPES, 0.2 M KCl, pH 7)
Ni<sup>2+</sup>-NTA-Agarose
K<sup>+</sup>–HEPES
NADH+H<sup>+</sup>
```

superscript (-1). Note the - is non-ascii

```
(OD 1 = 333 mg cdw l<sup>−1</sup>)
(50 mg l<sup>−1</sup>)
17 mg dcw l<sup>−1</sup>
(100 mg L<sup>−1</sup>)
(10<sup>−1</sup>−10<sup>−4</sup>)
(100 mg L<sup>−1</sup>)
(2 g L<sup>−1</sup>)
1.04 mol mol<sup>−1</sup> glucose
5 g L<sup>−1</sup> glucose
(1.04 ± 0.05 mol mol<sup>−1</sup>)
(300 liters h<sup>−1</sup> liter<sup>−1</sup> at 37°C)
5 g L<sup>−1</sup>
200 mg L<sup>−1</sup>
1.36 ± 0.11 mg L<sup>−1</sup>
0.11   mol (mol   glucose)<sup>−1</sup>
```

special:

```
Glc/leu<sup>−</sup>
<sup>1</sup>H
```

## Long Formula

```
(<em>F</em><sup><em>−</em></sup><em>mcrA</em>
Δ(<em>mrr-hsdRMS-mcrBC</em>) <em>φ</em>80<em>lacZ</em>Δ<em>M1</em>5
Δ<em>lacX</em>74 <em>recA</em>1 <em>endA</em>1 <em>araD</em>139
Δ(<em>ara, leu</em>)7697 <em>galU galK
λ</em><sup><em>−</em></sup><em>rpsL nupG</em>)

<em>gyrA</em>96, <em>thi</em>-1,
<em>hsdR</em>17(r<sub>K</sub>−m<sub>K+</sub>), <em>supE</em>44
<em>relA</em>1, Δ(<em>lac-proAB</em>), [F´<em>traD</em>36
<em>proABlaql</em><sup>q</sup><em>Z</em>Δ<em>M</em>15])

```

## for short

In different places:

```
<i>Saccharomyces cerevisiae</i>
<i>S. cerevisiae</i>
```

In one place, for short explicitly

```
yeast synthetic complete (YSC)
yeast extract peptone dextrose (YPD)
Embden‐Meyerhof‐Parnas (EMP)
α-acetolactate synthase (AlsS)
malonyl–palmitoyl transferase (MPT)
phosphopantetheine transferase (PPT)
phosphopantetheine transfereases (PPTs)
complete supplement mixture (CSM)
tricarboxylic acid cycle (TCA cycle)
ATP-citrate lyase (ACL)
Elementary mode (EM)
phosphoenolpyruvate sugar transferase system (PTS)
Luria–Bertani (LB)
ribosome binding site (RBS)
free fatty acids (FFAs)
pentose phosphate pathway (PPP)
Embden-Meyerhof-Parnas (EMP)
Entner-Doudoroff pathway (EDP)
HMG‐CoA reductase (HMGR)
dimethylallyl pyrophosphate (DMAPP)
ribosome binding site (RBS)
Luria–Bertani (LB)
```

special short:

```
l-glycerol 3-phosphate (l-G3P)
polyhydroxybutyrate (PHB)
acetyl phosphate (acetyl‐P)
coenzyme A (CoA)
human FAS (hFAS)
```

Dot representation

```
E. coli
S. cerevisiae
<i>A. terreus</i>
<i>R. eutropha</i>
<i>S. mutans</i>
<i>A. nidulans</i>
<i>Zymomonas mobilis</i>
<i>Z. mobilis</i>
<i>Escherichia coli</i>
<i>E. coli</i>
<i>A. nidulans</i>
<i>C. junos</i> and <i>A. annua</i>
<i>M. domestica</i>
<i>C. junos</i>
<i>A. annua</i>
<i>M. domestica</i>
<em>B. subtilis</em>
<em>S. meliloti</em>
<em>C. beijerinckii</em>
<em>T. brockii</em>
<em>P. notoginseng</em>
<em>P. ginseng</em>
```

## Case
All Upper case

```
PCR
DNA
MLS
NADPH
```

Camel case

```
GeneJET
SynPgPPDS
EtOH
```

start with lower

```
gapN
```

## dash-connected-words

All upper case

```
YSC-URA
YSC-URA-LEU
YSC-URA-LEU-HIS
ZW-PPD-A
```

Upper and lower case

```
CSM-Uracil
CSM-Uracil-Leucine
CSM-Uracil-Leucine-Histidine
Cre-Recombinase
YSC-URA-gal
PEG-LiAc
ATP-citrate
<i>Eco</i>RI-digested
UGT_Panax46-59
```

Camel case

```
Sigma-Aldrich
```

Lower first then upper

```
p415-GPD
p416-MCS-Tef
p416-MCS-GPD
p416-Cyc-CAD
acetyl‐CoA
<i>pdc-adhA-adhB-FRT</i>
(<i>Z. mobilis pdc-adhA</i>-<i>adhB-FRT-kan-FRT</i>)
pET3a-ybgC
pSP‐GM2
xylulose‐5‐phosphate
pBluSKP‐his
ampicillin‐resistance
pSP‐GM2‐his
pCIChE‐KK004
pyridoxine–HCl
thiamine–HCl
w303-1A (ura3-1)
(w303-1A <em>ura-</em> but all else prototrophic)
<span class="sc">d</span>-(+)-xylose

(partly) number only:
#+BEGIN_EXAMPLE
CIT-50
glyceraldehyde‐3‐phosphate
glucose‐6‐phosphate
2,3-oxidosqualene
3-hydroxy-3-methylglutaryl
2,3-butanediol
3‐hydroxybutyryl‐CoA
xylulose‐5‐phosphate
3‐hydroxy‐3‐methylglutaryl‐coenzyme
SCIST07‐12
pIST04‐06
SCIST07‐12
M1-93
amorph‐4,11‐diene
C18-120-5
HPX‐87H
(pIST04‐06)
pET-31b(+)
pTKIP-neo-KI06
loxp-kanMX-URA3-pBR322
YXWP-111(+)
thrABC
butyryl-CoA
kivD-ilvD
acetyl‐P
```

Number first (in this case also has "comma")

```
2,3-dioxygenase
```

But sometimes it is something else:

```
250-mL flasks glass bottles
15-mL cultivation
15-mL cultivation
```

But sometimes it seems normal. Probably just use a dictionary to
filter the good ones out.

```
genome-scanning
petroleum-based economy
top 12 value-added chemical
itaconic acid-derived products
easy-to-cultivate host system
wild-type
Flask-scale confirmation
over‐expression
in-vitro
re-oxidize
myo‐inositol
built-in M-fold
knock-out
```

Mixed with slash

```
HK/G6P-DH
CEN/ARS-based
```

non-ascii dash

```
pXP841‐hFASΔTE
FASN‐CpFatB1
pXP842‐hFAS‐TEII
pXP842‐hFAS‐CpFatB1
(2–3×)
20(<em>S</em>)–PPD
20(<em>S</em>)–Rh2
pXP100‐FAS2
l‐lysine
l‐isoleucine
```

Underline

```
pUC_adc_ctfAB_thlA
<em>glk_disambigR</em>
<em>glk_R100_for</em>
RP_Snf1_KO
FP_Opi1_KO
(Ilv2wt + Ilv5wt + Ilv3wt)
pKD13_uxaC_fwd
```

plus

```
YPD+G418
asRNA+mRNA
```

## slash/pattern

```
JB775/776

JB944/945, JB946/947, JB948/949, JB950/951, JB952/953, JB954/955,
JB956/957, JB824/825, JB958/959, JB960/961, JB962/963, JB964/965,
JB830/831, JB844/845, JB966/967, JB968/969, JB971/972, JB973/974

CIT1/PYC1, CIT1/PYC2
CIT1/ACO1

and/or
JC7‐ACS1/JC7‐ACS2
KK001/KK002
NADP/NADPH
NADP+/NADPH
w/o
Xa/LIC
pTA39/pTA36
TA11(pTA39/pTA36)
aspartate/2-oxobutyrate
XZ-ldhA-1/XZ-ldhA-2
XZ-ldhA-up/XZ-ldhA-down
XZ-pflB-1/XZ-pflB-2
knockout/tune‐down
yfjB-F-SacI/R-BamHI
<em>pntAB</em>-F-BamHI/R-PstI
pTKS/CS
pDL3/pCT24
(EPY213/pESC-ALD6-ACS1)
phospoenolpyruvate/pyruvate
TCS083/pLOI297
(S1/S2)
HPLC/ESIMS
EcoRI/HindIII
```

## non-latin

```
∆<i>ade3</i> ∆<i>bna2</i> ∆<i>tes1</i>
∆<i>fat1</i>, ∆<i>shm2</i>, and ∆<i>ade3</i>
<i>α</i>‐santalene
<i>β</i>‐ketothiolase
ρ‐amino benzoic acid
Δ<em>idh1/2</em>
Δ<em>idh1/2</em>
<em>Δsdh1Δsdh2Δidh1Δidp1</em>
adh1Δ
adh1ΔGPD1
ß‐farnesene
α‐humulene
α-acetolactate
poly-β-hydroxybutyrate (PHB)
```

## word + number

lower case (also pay attention to mixed italic tags and non-latin)

```
<i>ade3</i>, <i>bna2</i>, and <i>tes1</i>
p416
∆<i>utr4</i>, ∆<i>adi1</i>, ∆<i>bna3</i>
```

upper case

```
<i>CAD1</i>
G418
BY4741
COX4
<i>MET22</i>, <i>YNK1</i>, 
<i>PXA1</i>, <i>BNA5</i>, <i>BNA2</i>, <i>PYC1</i>
BY4741
SCKK005
BY4743
```

Mixed upper and lower

```
Ade3p
pLOI3951
pIYC08
pIYC04
pKK001
pBRThrABCR3
UGTPg35
CpFatB1
O157:H7 (EDL933)
```

middle


```
DH10B
CIT1 (YNR001C)
PYC1 (YGL062W)
ACO1 (YLR304C)
```

very rarely it is just a reference number:


```
accession number KJ653453
bank of Japan accession number AB326105
NCBI GenBank accession number NM_001183178.1
```

special

```
<em>idh1,2</em>
C14:0, C16:0 and C18:0
C16:1
<em>idh1</em>::kan
```

## units

```
168 mg/L
(-1)
50 μg/ml
37 °C
20 g/L
0.67 g/L
3 days
3 min
1.25 mL/min
210 nm
10 mmol/gDW/h
(g acetone/g glucose)
26 gDCW/L
(g of ethanol/g of sugars)
```

what is that underline?

More examples


```
6.7 g/L
20 g/L
5–10 µg
42°C
ca. 0.4 mL
from 5 to 15 min
50–100 µL
50 µg per transformation
incubated at 30°C for 18 h with shaking
YPD‐G418 plate (0.1 g/L G418)
nicotinic acid, 1 g;
20 mg/L
0.02 at 600 nm (OD<sub>600</sub>)
centrifuged at 5,000 rpm and 4°C for 5 min
14,000<i>g</i> for 1 min
300 mm × 7.8 mm
0.6 mL/min
5 mM
10–20 mg
16,000<i>g</i>
300 × 7.8 mm
0.6 mL/min
14.87 mg/gDW
0.21/h
27.86 mg/g
0.27 ± 0.01 and 0.02 ± 0.01 g/g glc
14.50 ± 2.9 mg/g
12.5 mg/g EtOH
37°C, pH 6.5, and 150 rpm, 350 ml
10–16 mg
10.2 kb
(1 mM)
(100 mM, pH 7.4)
30 °C, 250 rpm
200 μg/ml
45 s
95 °C
3.5 min
72 °C for 3.5 min
30 m×250 μm
ratio of 5:2 (v/v)
ratio of 2:5:2 (v/v/v)
1.1 ml/min
10% v/v
centrifugation at 4000 rpm for 5 min
300 mm x 7.8 mm
0.006 g/gDCW
0.3–0.4 gDCW/g
(80/100 mesh, 2.0 m×2.0 mm)
(0.2 M Tris–HCl, 2 mM MgSO<sub>4</sub>, pH 7.6)
(6000×<em>g</em>, 15 min)
(30,000×<em>g</em>, 30 min, 4 °C)
pH 7.8
−70 °C
12–14 kDa
(1.5×15 cm test tubes)
122 mM (7.1 g/l)
150 ml/min
16 000<em>g</em>
240 μg/l h
320±90 μg ethylene/g
0.2% (vol/vol)
12.8 g/liter
(37°C, 225 rpm)
7,000 × <em>g</em>
38.81 ± 0.91 (g/liter)
0.49 ± 0.01 (g/g)
99% (v:v)
5–7%
0.202 g Thr per gram of glucose
1.65 g/l/h
l‐lysine, 0.2 g
66 mM Tris–HCl (pH 9)
650 r.p.m.
2 × SSC
0.1 pM
3.457 mmol/gDCW/h
(7.5∼10.75 h)
(LCA K06/Na 1.6 × 150 mm; Sykam GmbH, Eresing, Germany)
(0, 2, 4, 6, 8, 10 ng/μL)
100 μL
(40–500 μM PPD)
20% (w/v) KOH and 50% (v/v)
72% (w/w)
hexene (35%) and octene (30%)
16 mm × 125 mm
(50 mM sodium phosphate, 300 mM sodium chloride, and 10 mM imidazole pH 8.0)
8–15 mass% or 15–28 mol%
43.5% (mol/mol)
3.08 ± 0.36 units/mg
6.9 mM/h
0.41 g/liter/h
CHCl<sub>3</sub>/CH<sub>3</sub>OH mixture (1:2, v/v)
0.2 cm
2.5 kV
∼0.005
1.5% (w/v)
(pH=8.0)
∼8 W in 5×5 s
∼0.5–0.9
(0.42 U/mg±0.02 U/mg—())
0.29±0.01 U/mg
(OD∼0.25)
(<em>μ</em>∼0.3 1/h; activity∼0.23 U/mg; )
100 ng/ml
0.29±0.01 U/mg
1 ml/L
100 μL/L
pH (~7)
69.16±1.65 μg/gDCW/h
(~0.03 g/g)
4% (wt/vol)
9% (w/v) xylose to 4% (w/v) ethanol in 48 h
9% (w/v) xylose
94.3 g dry cell/l
grown at 30°C and 180 rpm
(per liter)
```

Other notations:

```
10,000×<i>g</i>
99.5:0.5 ratio
```

ratio

```
NADPH/NADP<sup>+</sup> ratio
```

## Number

floating numbers, percentage

```
64.1 %
100 %
∼30 %
```

## Special

General:

```
MITOPROP II v1.101 program
Reference: EC: 4.1.2.9
CEN.PK113‐11C
CEN.PK 113‐11C
US8828694
(GAAGGAGATATACAT)
GATC<u>GAATTC</u><strong>ATG</strong>ACCAACCTACAGACTTTCGAG.
i.d.
in silico
```

Special Bioinformation words. These words are not common at
all. Should be easy to recognize. Actually most of them are around
italic.

```
<i>Saccharomyces cerevisiae</i>
<i>Error bars</i>
<i>Escherichia coli</i>
polyhydroxybutyrate
<i>Aspergillus nidulans</i>
<i>Pichia stipitis</i>
```

Places & Agent

```
(Zymo Research Corporation)
(Dionex, Sunnyvale, CA)
Shropshire, UK
Bio‐Rad Laboratories, Hercules, CA
Sigma‐Aldrich, St. Louis, MO
DNA 2.0 (Menlo Park, CA)
GenScript (Piscataway, NJ)
pESC‐HIS (Agilent Technologies, Santa Clara, CA)
pBluescript SK II (+) (Stratagene, La Jolla, CA)
Sigma–Aldrich, St. Louis, MO
DasGip, Jülich, Germany
Mettler Toledo, Columbus, OH
Sartorius, Göttingen, Germany
VWR International, Radnor, PA
Dionex, Sunnyvale, CA
Bio‐Rad Laboratories, Hercules, CA
(Ultrospec 3000, Analytik Jena, Jena, Germany)
(Philipps-Universität Marburg, Germany)
(Ultraschall Desintegrator Sonopuls HD60, Medizin- und Labortechnik, Hamburg, Germany)
(Ebersberg, Germany)
Taq-Mastermix (Qiagen GmbH, Hilden, Germany)
(Ingenius, R&D systems, Madison, WI, USA)
(Belach Biotechnology AB, Bromma, Sweden)
(ThermoOnix, Houston, TX)
(Palo Alto, CA)
Houston, TX
Hewlett Packard 8452A
(HPX-87H; Bio-Rad, Hercules, CA)
(Daejeon, Korea)
(VCX‐600; Sonics and Materials Inc., Newtown, CT)
(SpectraMax M2; Molecular Devices Co., Sunnyvale, CA)
(Qiagen, Chatsworth, CA)
(Genomic Tree, Daejeon, Korea)
(Bio‐Rad, Hercules, CA)
Ultrospec3000 spectrophotometer (Pharmacia Biotech, Uppsala, Sweden)
(model 2700 STAT; Yellow Springs Instrument, Yellow Springs, OH)
(Takara, Dalian, China)
(Genebank Biosciences Inc., Suzhou, China)
(GraphPad, San Diego, CA, USA)
(Stratagene, Santa Clara, CA)
(EUROSCARF, Frankfurt, Germany)
(New Brunswick Scientific, Enfield, CT)
(Shimadzu UV‐2450 spectrophotometer; Columbia, MD)
(KOD DNA polymerase; EMD Chemicals, San Diego, CA)
(New England Biolabs, Ipswich, MA)
(Carlsbad, CA)
(Hewlett-Packard, Avondale, PA)
(Synergy H1, BioTek)
(Agilent Technologies, Singapore)
(Qiagen, Valencia, CA)
(St. Louis, MO; )
(NEB, Ipswich, MA)
(Applied Biosystems, Beverly, MA)
(Difco, USA)
(Qiagen Inc., Valencia, CA)
Applikon, Delft, The Netherlands
Supelco, Munich, Germany
BioVision, USA
```

```
Thermo Fisher Scientific
(UV-160A, Shimadzu Europa GMBH)
(New England Biolabs)
```

## Enumeration/bulletin
```
(1) overexpression .. (2) sequential ..., and (3) high cell density
fermentation.

(i) (ii) (iii)
```

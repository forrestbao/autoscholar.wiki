# Introduction
This writing documents the feature engineering details with examples.

<!-- Finally, do normalization by TF-IDF (`feature_finalize`). -->

One thing to pay attention: there are many unicode, underline (` `)
(some are supposed to be spaces), dash (`‐`, `–`). Verify that they
are replaced in preprocessing step.

## Tag features
As noted in [[styling tag study|Styling Tags]], we are not using bold
`<b>` as a feature, because it is really used, and almost all uses are
as enumeration indexes (e.g. A, B, C).

For italic, we have several typical use-cases (out of a total of 5241
uses), summarized below. We should separate them in feature vector.

A scientific term:
- `<i>Saccharomyces cerevisiae</i>`
- `<i>S. cerevisiae</i>`
- `<i>Aspergillus nidulans</i>`

a reference "name" to some scitific code:
- `∆<i>ade3</i>`
- `Δ<em>idh1/2</em>`
- `<i>MET22</i>`
- `<em>idh1</em>`

sometimes just a single alphabet or number or sign:
- `<i>1</i>`
- `<i>r</i>`
- `<i>+</i>`
- `<i>.</i>`
- `<i>α</i>`, `<i>α</i>‐santalene`

Other types:
- As units: `10,000×<i>g</i>` (very rare)
- regular terms: `<i>Error bars</i>` (only one)

Italic (`<i>` and `<em>`) is very commonly used with `<sub>`.
- `P<sub><i>TEF1</i></sub>‐P<sub><i>PGK1</i></sub>`
- `<em>teII</em><sub><em>srf</em></sub>`
- `P<sub><em>TEF1</em></sub>`

Very rarely with `<sup>`:
- `<i>neo</i><sup><i>r</i></sup>`

One caveat: italic can be used *very extensively* on a long
formula. In such case, it can introduce noise, we might consider to
filter out italizing short phrases, or italic phrases that are very
densely located. E.g.:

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


## subscript-related

In case of alphabets with a number as subscript, it is a chemical
formula. The regexp can be: `letter + <sub>\d</sub>`.  This can also
be a little big imprecise, like `OD<sub>550</sub>`, but very rare.


- `NH<sub>4</sub>`
- `SO<sub>4</sub>`
- `ZnSO<sub>4</sub>`
- `7H<sub>2</sub>O`
- `CO<sub>2</sub>`
- `C<sub>16:1</sub>`
- `C<sub>16</sub>`

Other subscripts are pretty random, composing primarily with upper
case words. We are going to count the number of subscripts for such
cases.

- `P<sub>GPD</sub>`
- `<sub>ETOH/sugars</sub>`
- `T<sub><em>FBA1</em></sub>`
- `p416-UAS<sub>TEF</sub>-UAS<sub>CIT</sub>-UAS<sub>CLB</sub>-Gpd`

## superscript-related

A number in its scitific format. The pattern is a number followed by a
superscript of another number.

- `∼10<sup>6</sup>-fold`
- `22 nmol/10<sup>8</sup>`
- `120–150 μg/10<sup>8</sup>`
- `1×10<sup>7</sup> cells/ml`
- `10<sup>−1</sup>−10<sup>−4</sup>`

Superscript with (+) seems to always means some chemical
structure. Some times it is a single chemical element with one unit of
positive electric (e.g. `K<sup>+</sup>–HEPES`,
`Ni<sup>2+</sup>-NTA-Agarose`), other times, it is a special chemical
structure:

- `NADP<sup>+</sup>‐dependent`
- `NADP<sup>+</sup>`
- `kanMX<sup>+</sup>`
- `NADPH/NADP<sup>+</sup>`
- `NADH+H<sup>+</sup>`

As units. This pattern is a unit name followed by the superscript of a
number. Note the `-` is non-ascii.

- `1 lb/in<sup>2</sup>`
- `(OD 1 = 333 mg cdw l<sup>−1</sup>)`
- `(50 mg l<sup>−1</sup>)`
- `17 mg dcw l<sup>−1</sup>`
- `(100 mg L<sup>−1</sup>)`
- `(100 mg L<sup>−1</sup>)`
- `(2 g L<sup>−1</sup>)`
- `1.04 mol mol<sup>−1</sup> glucose`
- `5 g L<sup>−1</sup> glucose`
- `(1.04 ± 0.05 mol mol<sup>−1</sup>)`
- `(300 liters h<sup>−1</sup> liter<sup>−1</sup> at 37°C)`
- `5 g L<sup>−1</sup>`
- `200 mg L<sup>−1</sup>`
- `1.36 ± 0.11 mg L<sup>−1</sup>`
- `0.11   mol (mol   glucose)<sup>−1</sup>`

Other superscript, just count as "number of superscript".

- `<i>MATa SUC2 MAL2</i>‐<i>8</i><sup>c</sup>`
- `Acs<sup>L641P</sup>`
- `<i>neo</i><sup><i>r</i></sup>`
- `<i>neo</i><sup>r</sup>`
- `Acs<sup>L641P</sup>`
- `kan<sup>r</sup>`
- `e14<sup>−</sup>(McrA<sup>−</sup>)`
- `<i>y</i> = <i>y</i><sub><i>0</i></sub>e<sup>(<i>kt</i>)</sup>`
- `Glc/leu<sup>−</sup>`
- `<sup>1</sup>H`

## For short
A term may have a short name. This is typically the first alphabet of
each words (`yeast synthetic complete (YSC)`), but may be slightly
different, including:
- normal: `complete supplement mixture (CSM)`
- skip some words: `yeast extract peptone dextrose (YPD)`
- with dash: `Embden‐Meyerhof‐Parnas (EMP)`
- partly dashed: `malonyl–palmitoyl transferase (MPT)`
- multiple alphabets from one word: `phosphopantetheine transferase (PPT)`
- with -s suffix: `phosphopantetheine transfereases (PPTs)`
- some word unchanged: `tricarboxylic acid cycle (TCA cycle)`

More examples:
- ATP-citrate lyase (ACL)
- Elementary mode (EM)
- phosphoenolpyruvate sugar transferase system (PTS)
- Luria–Bertani (LB)
- ribosome binding site (RBS)
- free fatty acids (FFAs)
- pentose phosphate pathway (PPP)
- Embden-Meyerhof-Parnas (EMP)
- Entner-Doudoroff pathway (EDP)
- HMG‐CoA reductase (HMGR)
- dimethylallyl pyrophosphate (DMAPP)
- ribosome binding site (RBS)
- Luria–Bertani (LB)

Some special ones:
- α-acetolactate synthase (AlsS)
- l-glycerol 3-phosphate (l-G3P)
- polyhydroxybutyrate (PHB)
- acetyl phosphate (acetyl‐P)
- coenzyme A (CoA)
- human FAS (hFAS)

Some special shortcuts in chemical using "dot notation", which may
also introduce noise. One thing to notice that these are often
italized.

- S. cerevisiae: stands for Saccharomyces cerevisiae
- Z. mobilis: Zymomonas mobilis
- E. coli: Escherichia coli
- A. nidulans
- A. terreus
- A. annua
- B. subtilis
- C. beijerinckii
- C. junos
- R. eutropha
- M. domestica
- P. notoginseng
- P. ginseng
- S. mutans
- S. meliloti
- T. brockii

## Case

These are pretty straight-forward:
- All Upper case: PCR, DNA, MLS, NADPH
- Camel case: GeneJET, SynPgPPDS, EtOH
- start with lower: gapN


## Dash pattern
All upper case:

- YSC-URA
- YSC-URA-LEU
- YSC-URA-LEU-HIS
- ZW-PPD-A

Upper and lower case:

- CSM-Uracil
- CSM-Uracil-Leucine
- CSM-Uracil-Leucine-Histidine
- Cre-Recombinase
- YSC-URA-gal
- PEG-LiAc
- ATP-citrate
- <i>Eco</i>RI-digested
- UGT_Panax46-59

Camel case: Sigma-Aldrich


Lower first then upper

- p415-GPD
- p416-MCS-Tef
- acetyl‐CoA
- pdc-adhA-adhB-FRT
- pET3a-ybgC
- pSP‐GM2
- xylulose‐5‐phosphate
- pBluSKP‐his
- ampicillin‐resistance
- pSP‐GM2‐his
- pCIChE‐KK004
- pyridoxine–HCl
- thiamine–HCl
- w303-1A

(partly) number only:

- `CIT-50`
- `glyceraldehyde‐3‐phosphate`
- `2,3-oxidosqualene`
- `3-hydroxy-3-methylglutaryl`
- `3‐hydroxybutyryl‐CoA`
- `SCIST07‐12`
- `pIST04‐06`
- `M1-93`
- `amorph‐4,11‐diene`
- `C18-120-5`
- `HPX‐87H`
- `pTKIP-neo-KI06`
- `loxp-kanMX-URA3-pBR322`
- `YXWP-111`

But be aware, it can be something else: `250-mL`. Or can be just a
very normal dash connected words. They are certainly different (more
normal) from the above These can be probably filtered out by using a
dictionary.

- genome-scanning
- petroleum-based economy
- top 12 value-added chemical
- itaconic acid-derived products
- easy-to-cultivate host system
- wild-type
- Flask-scale confirmation
- over‐expression
- in-vitro
- re-oxidize
- myo‐inositol
- built-in M-fold
- knock-out

## Mixed pattern

- JC7‐ACS1/JC7‐ACS2
- HK/G6P-DH
- CEN/ARS-based
- XZ-ldhA-1/XZ-ldhA-2
- yfjB-F-SacI/R-BamHI
- EPY213/pESC-ALD6-ACS1

## Underline

- pUC_adc_ctfAB_thlA
- glk_disambigR
- glk_R100_for
- RP_Snf1_KO
- FP_Opi1_KO
- (Ilv2wt + Ilv5wt + Ilv3wt)
- pKD13_uxaC_fwd

## plus

- YPD+G418
- asRNA+mRNA

## slash pattern

Serial numbers:
- JB775/776
- CIT1/PYC1
- KK001/KK002
- NADP+/NADPH
- Xa/LIC
- pTA39/pTA36
- TA11(pTA39/pTA36)
- aspartate/2-oxobutyrate
- pDL3/pCT24
- TCS083/pLOI297

Normal words
- w/o
- and/or
- knockout/tune‐down
- phospoenolpyruvate/pyruvate

## non-latin
- `∆<i>ade3</i> ∆<i>bna2</i> ∆<i>tes1</i>`
- `∆<i>fat1</i>, ∆<i>shm2</i>, and ∆<i>ade3</i>`
- `<i>α</i>‐santalene`
- `<i>β</i>‐ketothiolase`
- `ρ‐amino benzoic acid`
- `Δ<em>idh1/2</em>`
- `Δ<em>idh1/2</em>`
- `<em>Δsdh1Δsdh2Δidh1Δidp1</em>`
- `adh1Δ`
- `adh1ΔGPD1`
- `ß‐farnesene`
- `α‐humulene`
- `α-acetolactate`
- `poly-β-hydroxybutyrate (PHB)`

## word + number

lower case


- `<i>ade3</i>, <i>bna2</i>, and <i>tes1</i>`
- `p416`
- `∆<i>utr4</i>, ∆<i>adi1</i>, ∆<i>bna3</i>`

upper case

- `CAD1`
- `G418`
- `BY4743`

Mixed upper and lower
- `Ade3p`
- `pLOI3951`
- `pKK001`
- `CpFatB1`
- `O157:H7`

Number in the middle
- `DH10B`
- `YNR001C`
- `YGL062W`
- `YLR304C`

very rarely it is just a reference number:
- `KJ653453`
- `AB326105`
- `NM_001183178.1`

## Units

- `168 mg/L`
- `(-1)`
- `50 μg/ml`
- `37 °C`
- `20 g/L`
- `0.67 g/L`
- `3 days`
- `3 min`
- `1.25 mL/min`
- `210 nm`
- `10 mmol/gDW/h`
- `(g acetone/g glucose)`
- `26 gDCW/L`
- `(g of ethanol/g of sugars)`
- `6.7 g/L`
- `20 g/L`
- `5–10 µg`
- `42°C`
- `ca. 0.4 mL`
- `from 5 to 15 min`
- `50–100 µL`
- `50 µg per transformation`
- `incubated at 30°C for 18 h with shaking`
- `YPD‐G418 plate (0.1 g/L G418)`
- `nicotinic acid, 1 g;`
- `20 mg/L`
- `0.02 at 600 nm (OD<sub>600</sub>)`
- `centrifuged at 5,000 rpm and 4°C for 5 min`
- `14,000<i>g</i> for 1 min`
- `300 mm × 7.8 mm`
- `0.6 mL/min`
- `5 mM`
- `10–20 mg`
- `16,000<i>g</i>`
- `300 × 7.8 mm`
- `0.6 mL/min`
- `14.87 mg/gDW`
- `0.21/h`
- `27.86 mg/g`
- `0.27 ± 0.01 and 0.02 ± 0.01 g/g glc`
- `14.50 ± 2.9 mg/g`
- `12.5 mg/g EtOH`
- `37°C, pH 6.5, and 150 rpm, 350 ml`
- `10–16 mg`
- `10.2 kb`
- `(1 mM)`
- `(100 mM, pH 7.4)`
- `30 °C, 250 rpm`
- `200 μg/ml`
- `45 s`
- `95 °C`
- `3.5 min`
- `72 °C for 3.5 min`
- `30 m×250 μm`
- `ratio of 5:2 (v/v)`
- `ratio of 2:5:2 (v/v/v)`
- `1.1 ml/min`
- `10% v/v`
- `centrifugation at 4000 rpm for 5 min`
- `300 mm x 7.8 mm`
- `0.006 g/gDCW`
- `0.3–0.4 gDCW/g`
- `(80/100 mesh, 2.0 m×2.0 mm)`
- `(0.2 M Tris–HCl, 2 mM MgSO<sub>4</sub>, pH 7.6)`
- `(6000×<em>g</em>, 15 min)`
- `(30,000×<em>g</em>, 30 min, 4 °C)`
- `pH 7.8`
- `−70 °C`
- `12–14 kDa`
- `(1.5×15 cm test tubes)`
- `122 mM (7.1 g/l)`
- `150 ml/min`
- `16 000<em>g</em>`
- `240 μg/l h`
- `320±90 μg ethylene/g`
- `0.2% (vol/vol)`
- `12.8 g/liter`
- `(37°C, 225 rpm)`
- `7,000 × <em>g</em>`
- `38.81 ± 0.91 (g/liter)`
- `0.49 ± 0.01 (g/g)`
- `99% (v:v)`
- `5–7%`
- `0.202 g Thr per gram of glucose`
- `1.65 g/l/h`
- `l‐lysine, 0.2 g`
- `66 mM Tris–HCl (pH 9)`
- `650 r.p.m.`
- `2 × SSC`
- `0.1 pM`
- `3.457 mmol/gDCW/h`
- `(7.5∼10.75 h)`
- `(LCA K06/Na 1.6 × 150 mm; Sykam GmbH, Eresing, Germany)`
- `(0, 2, 4, 6, 8, 10 ng/μL)`
- `100 μL`
- `(40–500 μM PPD)`
- `20% (w/v) KOH and 50% (v/v)`
- `72% (w/w)`
- `hexene (35%) and octene (30%)`
- `16 mm × 125 mm`
- `(50 mM sodium phosphate, 300 mM sodium chloride, and 10 mM imidazole pH 8.0)`
- `8–15 mass% or 15–28 mol%`
- `43.5% (mol/mol)`
- `3.08 ± 0.36 units/mg`
- `6.9 mM/h`
- `0.41 g/liter/h`
- `CHCl<sub>3</sub>/CH<sub>3</sub>OH mixture (1:2, v/v)`
- `0.2 cm`
- `2.5 kV`
- `∼0.005`
- `1.5% (w/v)`
- `(pH=8.0)`
- `∼8 W in 5×5 s`
- `∼0.5–0.9`
- `(0.42 U/mg±0.02 U/mg—())`
- `0.29±0.01 U/mg`
- `(OD∼0.25)`
- `(<em>μ</em>∼0.3 1/h; activity∼0.23 U/mg; )`
- `100 ng/ml`
- `0.29±0.01 U/mg`
- `1 ml/L`
- `100 μL/L`
- `pH (~7)`
- `69.16±1.65 μg/gDCW/h`
- `(~0.03 g/g)`
- `4% (wt/vol)`
- `9% (w/v) xylose to 4% (w/v) ethanol in 48 h`
- `9% (w/v) xylose`
- `94.3 g dry cell/l`
- `grown at 30°C and 180 rpm`
- `(per liter)`
- `NADPH/NADP<sup>+</sup> ratio`
- `10,000×<i>g</i>`
- `99.5:0.5 ratio`

## Number

- floating numbers, percentage
  - `64.1 %`
  - `100 %`
  - `∼30 %`
- integer numbers
- scitific numbers: as discussed in `<sup>` section.

## Places & Agent

- `(Zymo Research Corporation)`
- `(Dionex, Sunnyvale, CA)`
- `Shropshire, UK`
- `Bio‐Rad Laboratories, Hercules, CA`
- `Sigma‐Aldrich, St. Louis, MO`
- `DNA 2.0 (Menlo Park, CA)`
- `GenScript (Piscataway, NJ)`
- `pESC‐HIS (Agilent Technologies, Santa Clara, CA)`
- `pBluescript SK II (+) (Stratagene, La Jolla, CA)`
- `Sigma–Aldrich, St. Louis, MO`
- `DasGip, Jülich, Germany`
- `Mettler Toledo, Columbus, OH`
- `Sartorius, Göttingen, Germany`
- `VWR International, Radnor, PA`
- `Dionex, Sunnyvale, CA`
- `Bio‐Rad Laboratories, Hercules, CA`
- `(Ultrospec 3000, Analytik Jena, Jena, Germany)`
- `(Philipps-Universität Marburg, Germany)`
- `(Ultraschall Desintegrator Sonopuls HD60, Medizin- und Labortechnik, Hamburg, Germany)`
- `(Ebersberg, Germany)`
- `Taq-Mastermix (Qiagen GmbH, Hilden, Germany)`
- `(Ingenius, R&D systems, Madison, WI, USA)`
- `(Belach Biotechnology AB, Bromma, Sweden)`
- `(ThermoOnix, Houston, TX)`
- `(Palo Alto, CA)`
- `Houston, TX`
- `Hewlett Packard 8452A`
- `(HPX-87H; Bio-Rad, Hercules, CA)`
- `(Daejeon, Korea)`
- `(VCX‐600; Sonics and Materials Inc., Newtown, CT)`
- `(SpectraMax M2; Molecular Devices Co., Sunnyvale, CA)`
- `(Qiagen, Chatsworth, CA)`
- `(Genomic Tree, Daejeon, Korea)`
- `(Bio‐Rad, Hercules, CA)`
- `Ultrospec3000 spectrophotometer (Pharmacia Biotech, Uppsala, Sweden)`
- `(model 2700 STAT; Yellow Springs Instrument, Yellow Springs, OH)`
- `(Takara, Dalian, China)`
- `(Genebank Biosciences Inc., Suzhou, China)`
- `(GraphPad, San Diego, CA, USA)`
- `(Stratagene, Santa Clara, CA)`
- `(EUROSCARF, Frankfurt, Germany)`
- `(New Brunswick Scientific, Enfield, CT)`
- `(Shimadzu UV‐2450 spectrophotometer; Columbia, MD)`
- `(KOD DNA polymerase; EMD Chemicals, San Diego, CA)`
- `(New England Biolabs, Ipswich, MA)`
- `(Carlsbad, CA)`
- `(Hewlett-Packard, Avondale, PA)`
- `(Synergy H1, BioTek)`
- `(Agilent Technologies, Singapore)`
- `(Qiagen, Valencia, CA)`
- `(St. Louis, MO; )`
- `(NEB, Ipswich, MA)`
- `(Applied Biosystems, Beverly, MA)`
- `(Difco, USA)`
- `(Qiagen Inc., Valencia, CA)`
- `Applikon, Delft, The Netherlands`
- `Supelco, Munich, Germany`
- `BioVision, USA`

Other agents
- `Thermo Fisher Scientific`
- `(UV-160A, Shimadzu Europa GMBH)`
- `(New England Biolabs)`

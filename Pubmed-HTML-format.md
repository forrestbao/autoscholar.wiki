In Pubmed format, the paper contents are under an `<div>` node, one of whose `class` attribute is `article`. 

## Sections
Then each section, such as Abstract, Introduction, Acknowledgments, References, is a `<div class="tsec sec">` node. If the section has no head, its `class` attribute will further have a value `headless`, such as the "Introduction" section (`<div id="idm140308529210416" class="tsec sec headless whole_rhythm">`) of [this paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC123913/?tool=pmcentrez&report=abstract).
### Subsections
Sections are break into subsections, each of which is a `<div class="sec">` node.
### Numbering of sections and subsections
A headed **main-body** (not Abstract, not Acknowledgment, not References) section or subsection (see below) has an `id` of value in the form of `__sec\d+`, e.g., `id=__sec2`. The numbering for headed (sub)sections is continues without distinguishing subsections and sections. 
#### Paragraphs
A regular paragraph (not caption/footnote of a table/figure) is a `<p>` node with the attribute `id` of value in the form of `__p\d+`, e.g., `<p id="__p10">`. 

An illustrative example is as follows:
```html
<div class="tsec sec" id="__sec2">
  <h2 class="head">Methods</h2>
  <div class="sec" id="__sec3">
    <h3>Data preparation</h3>
    <p id="__p10">Data is very important.</p>
    <p id="__p11">Our data is real. </p>
  <div class="sec" id="__sec4">
    <h3>Denoising</h3>    
    <p id="__p12">Data can be noisy.</p>
    <p id="__p13">Hence we clean it up. </p>
  <div class="sec" id="__sec4">
    <h3>Building the model</h3>    
</div>
```
We extract main-body paragraphs by first finding the `id` (denoted as `max_pid`) of the `<p>` node under the `<div>` of the largest `id` of the format `__sec\d+`. Then we extract all `<p>` nodes whose `id` is between 1 and `max_pid`.

We haven't seen any `<p>` node directly under a section node `<div class="tsec sec">`. Nor have we seen sub-sub-sections. 

## Figures and tables
A figure or table caption is a `<div class="caption">` node, under which is only one `<p>` node. 

A table may have a footnote, which is a `<div class="tblwrap-foot">` node, under which is only one `<div>` node. 

## Styles
* Bibliographical citations are in number style. A citation is an `<a>` node, one of whose `class` value is `bibr`. 
* A cross-reference to a table or a figure is an `<a class=fig-table-link>` node. 
* `<em>`, `<sub>`, `<sup>`, and `<strong>`. 
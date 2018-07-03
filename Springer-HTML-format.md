Extracting text from Springer's HTML pages for papers is a little bit tricky as they use frames and intensive amount of javascripts. 

Here is the breakdown of the HTML structure, with many nodes skipped between consecutive nodes. 
* `<main id="main-content" class="main-wrapper">`
  * `<article class="main-body__content">`
     * `<section class="Abstract">`
     * `<div id="body">` which contains the major text part of a paper
        1. `<section id = "Sec1">`   which is one section 
           1. `<div class="content">`  which are all subsections
              1. `<section id="Sec2">`  which is one subsection 
        2. `<section id = "Sec7">`
     * `<section class="Notes">`
     * `<section class="SupplimentaryMaterial">`
     * `<section class="Bib1">`
     * And many others, like authors and affiliations, conflict of interest, etc. 

The Abstract, and many other appendix-like sections are `<section>` siblings of the `<div id="body">` node. 

There can be multiple child `<section>` nodes under the `<div id="body">` node. Each of them has the `id` attribute with a value `Sec[\d]+`, e.g., Sec3, Sec1. Among them, some of the `<section>` nodes are children of others, the former of which are subsections. 

Each `<section>` node breakdown as follows:
```html
<section id="Sec1" tabindex="-1" class="Section1 RenderAsSection1 SectionTypeIntroduction">
   <h2 class="Heading">Introduction</h2>
   <div class="content">
      <p class="Para">1st paragraph. Let's <em>look at</em> method by Li et al. in
           <span class="CitationRef"><a href="#CR39">2011</a></span> 
      </p> 
      <div class="Para">2nd paragraph that has a figure in it. 
          <figure class="Figure">
          </figure> 
      </div> 
      <div class="Para">3rd paragraph that has a table  in it. 
          <div class="Table">
          </div> 
      </div> 
   </div>
</section>
```
Note that if a paragraph is right before a figure/table, it is not under a `<p>` node but a `<div class="Para">` node. But this `<div class="Para">` node also includes the figure/table, captions, and footnotes. This is the tricky part. Hence we extract figure/table captions/foonotes first, then delete/decompose the figure/table nodes, and then extract text remaining in the `<div class="Para">` node. 

## Figures

Figures are under `<figure>` nodes, each of which has only one child node `<figcaption>` which is like this: 
```html
<figcaption class="Caption" lang="en">
   <div class="CaptionContent">
      <span class="CaptionNumber">Fig. 3</span>
      <p class="SimplePara">This is a caption</p>
   </div>
</figcaption>
```
So far we haven't seen footnotes for figures. 

## Tables

Tables are `<div class="Table">` nodes. Each such table node is organized as follows: 
* The table caption is in a `<div>` node as follows:
```html
<div class="CaptionContent">
   <span class=CaptionNumber> Table 2</span>
   <p class="SimplePara"> What the table is about </p> 
</div>
```
* The table itself in a `<table>` node. Headers are in the only `<thead>` node and the contents are in the only `<tbody>` nodes. Columns and rows are separated by `<td>` and `<tr>` nodes. 
* Lastly, the footnote of the table is in a `<div class=TableFooter>` node which contains at least one `<p>` node.

## Styles 
* Italic fonts are in `<em>` tags. 
* Bold text is in `<strong>` tags. 
* Citations to references are like this: 
```html
(Einstein et al. <span class="CitationRef"><a href="#CR39">2011</a></span>)
```
where the hyperlink is on the year, not covering the author names. 
* Similarly, links to figures or tables are like this: 
```html
(Fig. <span class="InternalRef"><a href="#Fig2">2</a></span>)
```
where the hyperlink is only on the figure/table number but not the "Fig." or "Table" part. 
*However*, there are cases that cross-references are in <span> nodes without any attribute. 

# Heuristics

1. Extract all regular paragraphs except those right before figures/tables using `<p class="Para">` tags. 
2. Extract all figure/table captions and footnotes using `<div class="CaptionContent">` and `<div class="TableFooter">` tags. 
3. Remove all `<div class="Table">` and `<figure>` node. Then Extract content under `<div class="Para">` has only the paragraph right before a table/figure left (the table/figure removed in the previous step). 


Extracting text from Springer's HTML pages for papers is a little bit tricky as they use frames and intensive amount of javascripts. 

Here is the breakdown of the HTML structure, with many nodes skipped between consecutive nodes. 
* `<main id="main-content" class="main-wrapper">`
  * `<article class="main-body__content">`
     * `<section class="Abstract">`
     * `<div id="body">`
        1. `<section id = "Sec1">`
        2. `<section id = "Sec2">`

There can be multiple child `<section>` nodes under the `<div id="body">` node, whereas the Abstract is a `<section>` node as a silbling  of the `<div id="body">` node. 

Each `<section>` node breakdown as follows:
```html
<section id="Sec1" tabindex="-1" class="Section1 RenderAsSection1 SectionTypeIntroduction">
   <h2 class="Heading">Introduction</h2>
   <div class="content">
      <p class="Para">First paragraph.</p> 
      <p class="Para">Second paragraph.</p> 
   </div>
</section>
```

For regular and abstract sections, the `id` attribute has a value `(Sec|Abs) [\d]+`, e.g., Sec3, Abs1. Other sections' `id` attributes can be "Notes", "SupplimentaryMaterial", "Bib1", and "authorsandaffiliations"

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

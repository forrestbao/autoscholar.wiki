In an American Society for Microbiology page, the article is under a `<div class="article fulltext-view" itemprop="articleBody">` node.

# Abstract
Abstract paragraphs are tricky to extract in ASM style. The first paragraph is under a `<div id="abstract-1" class="section abstract">` node. But other paragraphs are siblings of the `<div>` node. 

# Main body
The main body of a paper is as follows
```html
<div id="sec-1" class="section">
   <h2>The section head </h2> 
   <div id="sec-2" class="subsections">
     <p id="p-20">
       <span>Heading of this subsection</span> 
      First paragraph 
     </p>
     <p id="p-21">Second paragraph 
     </p>
   </div>
</div>   
```
Note that sections and subsections share the same `id` counter. 

A normal (sub)section `<div>` node has only `(sub)section` as the value for the attribute `class`. But appendix-type sections, such as Acknowledgements, have more values. Alternatively, a normal (sub)section has an `id` that is `sec-[\d]+`, e.g., "sec-11", while appendix-type sections are not. Note that a subsection head is in the `<p>` node of the first paragraph. 

Each `<p>` node has an `id` in the format of `p-[\d]+`. The numbering starts with 1 for the first paragraph of abstract. All figures and tables have a pid greater than the very last appendix paragraph. 

# Tables and figures
* A table is a sibling node to a normal `<p>` node under a (sub)section `<div>` node. The caption of the table is organized as follows:
```html
<div class="table-caption">
        <span class="table-label">TABLE 4.</span> 
        <p id="p-53" class="first-child">This is a caption<sup><em>a</em></sup></p>
</div>
```
* Similarly, the caption of a figure is like this:
```html
<div class="fig-caption">
       <span class="fig-label">FIG. 3.</span> 
       <p id="p-42" class="first-child">This is a figure caption. </p>
</div>
```
A node of `<sup><em>` tag shall be removed as it is a link to a footnote of a table/figure. 

# Cross-References 
* Citations in ASM style are number only. Each number is embraced in a hyperlink like this:
```html
<a id="xref-ref-14-1" class="xref-bibr" href="#ref-14">14</a>
```
* Links to tables/figures are like this:
```html
Table  <a id="xref-table-wrap-2-2" class="xref-table" href="#T2">2</a> 
Fig. <a id="xref-fig-2-3" class="xref-fig" href="#F2">2C and D</a>
```

# Inline equations
Inline equations (or maybe more equations), are rendered into images:
```html
<span class="inline-formula" id="inline-formula-1">
     <img class="math tex" alt="Formula" src="297_files/tex-math-1.gif">
</span>
```

# Style
The ASM-style use `<em>`, `<sub>`, and `<sup>` nodes. Bold faces are not seen yet. 

# Heuristics
* Normal paragraphs and captions: Extract all `<p>` nodes under any `<div>` that is of `class="section"`,  `class="subsection"` and/or `id` has a value `sec-[\d]+`. 
* Abstract paragraphs: Among `<p>` nodes extracted, find the lowest `id`. Extract all `<p>` nodes of `id` from `p-1` to `p-THE_LOWEST_ID`
* Keep all `<em>`, `<sub>`, and `<sup>` nodes. 
* Section heads are preserved in `<span>` nodes. 
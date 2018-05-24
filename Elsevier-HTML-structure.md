Full text of a paper is only accessible if using a web browser from an IP, e.g., a university library, that has access to the paper. Otherwise (e.g., using Python's urllib), full text will not be returned but only title, authors, abstract, keywords, etc.

The full text webpage of a paper at Elsevier has 3 columns. The middle column with the tag `<article>` has the paper with some header and footnote contents, e.g., logo of journal and copyright claim. The other two columns are for navigational purposes. 

The title of the paper is under the only `<span class="title-text">` node. 

## The structure of the paper can be recognized by the `class` and/or `id` attributes of a `<div>`:  
* The abstract is under a `<div class="Abstract">` node, under which there are two sub-divs:
  * `<div class="abstract author">`, the original abstract by the authors, and
  * `<div class="abstract graphical">`, the bullet point format "highlights"
Under both abstract sub-divs, the text is in `<p>` nodes. 
* The keywords are under a `<div class="Keywords">` node, where each keyword is under a `<div class="keyword">` node.
* The body (main text, tables and figures) are under the only `<div class="Body" id="body">` node. The "true body" which excludes aknowledgement, appendexes, etc., are in the (only, unconfirmed) `<div>` node without no attribute. The "true body" consists of many `<section>` nodes. For example, this is an example section with a subsection nested:
  ```html
  <section id="s0010">
   <h2>5. Conclusion</h2>
     <p id="p0160">
       <em>NLP</em><span><span>is a very interesting area of study. </span></span></p>
     <section id="s0015"
    <h3 id="sect0100">5.1 Why</h3>
     <p id="p0160">We just love it! </p>
  </section>
  ``` 
  All sections, subsection, subsubsections, ..., are `<section>` nodes. A subsection is a child of a section in the HTML parsing tree. 

## Each of `<section>` node has two parts:

1. the section head (e.g., Conclusion, or Introduction) in one pair of `<h >` tag (`h2` for section, `h3` for subsection, ...), and 
2. the paragraphs, in `<p>` nodes. 
   * The caption of a figure is a `<p>` node under a `<figure>` node represents a figure, where the caption is in a `<div class="captions">` node like this: 
      ```html 
         <div class="captions">
           <span>
             <p id="sp0005"><span class="label">Fig. 1</span>
              Here is the caption
             </p>
           </span>
         </div>
      ```
   * the caption and note (if applicable) of table are `<p>` nodes under a `<div>` node whose attribute `class` starting with string `tables`. Like this: 
     ```html
      <div class="tables frame-topbot rowsep-0 colsep-0" id="t0005">
        <div class="captions"><span><p id="sp0050"><span class="label">Table 1</span> This is a caption</p></span></div>
        <div class="groups">
          <table><thead><tr><th>Column 1</th><th>Column 2</th></thead>
                 <tbody><tr><td>Row1</td><td>Row 1</td></tr></tbody>
          </table>
        </div>
        <p class="legend"><p id="sp0055"><em>Notes</em>: Here is a note.</p></p>
      </div>
     ```
There can be no or more than one `<span>` nodes under one `<p>` node. 

### Text styles 
* The italic text, superscripts, and subscripts are in `<em>`, `<sup>`, and `<sub>` nodes, respectively. 
* An `<a class="workspace-trigger">` node is for cross reference
   * if citing a paper, then like this `<a class="workspace-trigger" href="#bib13" name="bbib13">Bao et al., 2009</a>`
   * elif citing a figure or table, then like this `<a name="bf0005" href="#f0005" class="workspace-trigger">Fig. 1</a>`

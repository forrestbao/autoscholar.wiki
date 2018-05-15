Full text of a paper is only accessible if using a web browser from an IP, e.g., a university library, that has access to the paper. Otherwise (e.g., using Python's urllib), full text will not be returned but only title, authors, abstract, keywords, etc.

The full text webpage of a paper at Elsevier has 3 columns. The middle column with the tag `<article>` has the paper with some header and footnote contents, e.g., logo of journal and copyright claim. The other two columns are for navigational purposes. 

The structure of the paper can be recognized by the `class` and/or `id` attributes of a `<div>`:  
* The abstract is under a `<div class="Abstract">` node. 
* The keywords are under a `<div class="Keywords">` node, where each keyword is under a `<div class="keyword">` node.
* The body (main text, tables and figures) are under a `<div class="Body" id="body">` node. 

The body consists of many `<section>` nodes, each of which has two parts:
1. the section head (e.g., Conclusion, or Introduction) in one pair of `<h>` tag, and 
2. the paragraphs, in at least one pair of `<p>` tag. 

For example, this is an example section:
```html
<section id="s0085">
   <h2 id="sect0100">5. Conclusions</h2>
     <p id="p0160">
       <em>NLP</em><span><span>is a very interesting area of study. </span></span></p></section>
``` 
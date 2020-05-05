HTML: HyperText Markup Language  
HTML defines the **structure** of a web page.

CSS: Cascading Style Sheets
CSS controls the presentation of the HTML.  

Things happened when clicking on a link: 
- web browser sends a request to web servers  
- web server find the html file for the request  
- web server sends the html file back to the web browser
- web browser displays the html file in its window  

Markup language vs WYSIWYG (what-you-see-is-what-you-get):  
WYSWYG: sort of like visual basic, or RDEL. It hides the markup language.   

**Element** = Opening tag + content + closing tag  
**Attribute** of an element provides additional information about an element.  

When you design your web pages, you typically start with the bigger chunks (the block elements) and then add in the inline elements as you refine the page.  
Also note that "&" is always the beginning of a code entity

__Character entities__ are used to handle special characters. Ex: `&lt;` for "<" and `&gt;` for ">". Also note that "&" is used for the beginning of all the character entities, so you will have to use `&amp;` to really have it in your content.   

### Elements
`<a>`: a elements represent links to another page. The `href` attribute (hypertext reference) specifies a destination of the link. The `title` attribute represents a tooltip.   

Organize your html files and resources. Create a structure that makes sense (ex: hierarchical structure for html files and a folder for images). You don't want to re-arrange and change the paths while your website grows.  

`<q>`: indicates a quote. It is an inline element. For example: `<q>A ship in port is safe, but that is not what ships are built for.</q>`  
It will display double quotes on browsers. However, the difference from using a double quote character is:
- Using a double quote is not necessarily for an actual quote.  
- If you are using non-English languages, other methods might be used.  
- Good to have it as structure than just characters. For example it might be useful for a search engine that scours the Web to look for pages with quotes.  

`<blockquote>`: used to display longer quotes. It is almost like a new paragraph with indents. It is a block element. It will look like:  

      堅強起來  
      才不會失去溫柔    


`<br>`: to insert a linebreak. It's an element without any content. Hence it does not need to have a closing tag (`</br>`). This is called a *void element*.  

`<li>`: to indicate a list item.  
`<ol>` or `<ul>`: to indicate if it is an order list or unordered list. Ordered lists have number index, while unordered lists have dots (in FireFox).  

### Versions
HTML 3 (1995): the browser war between Internet Explorer and Netscape browser. You usually need to write two versions of HTML for each browser.  

HTML 4 (1998): World Wide Web Consortium (W3C) wants to bring one HTML to rule them all. Their plan is to have HTML for structure and CSS for presentation and convince the browser companies that it's for the best interests for everyone. HTML 4.01 satisfies this.  

HTML 5 (2009): With features for blog-like elements, new video and graphic capacities, and capacities for web applications, HTML 5 has become the standard, as developers want to have their web pages to be more like applications than documents. HTML 5 is the first time the applications are standardized, like social media apps, mapping apps, etc.  

To specify that this html file is using the newest standard, which is HTML 5: 
```
<!doctype html>
```
It means all the following standard versions (HTML 6, HTML 7, HTML 20 ...) need to be **backward compatible**.  

To specify the character encoding of HTML texts:  
```
<meta charset="utf-8">
```

W3C provides a [validator](https://validator.w3.org/) for checking HTML syntax.  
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

### Elements
`<a>`: a elements represent links to another page. The `href` attribute (hypertext reference) specifies a destination of the link.  

Organize your html files and resources. Create a structure that makes sense (ex: hierarchical structure for html files and a folder for images). You don't want to re-arrange and change the paths while your website grows.  

`<q>`: indicates a quote. For example: `<q>A ship in port is safe, but that is not what ships are built for.</q>`  
It will display double quotes on browsers. However, the difference from using a double quote character is:
- Using a double quote is not necessarily for an actual quote.  
- If you are using non-English languages, other methods might be used.  
- Good to have it as structure than just characters. For example it might be useful for a search engine that scours the Web to look for pages with quotes.  

`blockquote`: used to display longer quotes. It create have a new line for the long quote. It will look like:  
      堅強起來  
      才不會失去溫柔  
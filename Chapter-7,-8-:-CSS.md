### CSS: Cascading Style Sheet
To use CSS:
1. Inside HTML
```
<head>
    <style>
        p: {
            background-color: red;  
        }
    </style>
</head>
```
2. Referring to a file
```
<head>
    <link type="text/css" rel="stylesheet" href="../style.css">
</head>
```

Terminology:
- **Rule**: has one or more **selectors** to select which elements to apply properties (`Arial`) the **style** (`font-family`)  
- **Class**: used in both HTML and CSS to define a group of elements and apply styles to the group.  
```
/* In HTML */
<p class="coffee vegan">

/* In CSS */
.coffee { color: maroon; }
```

Inheritance:  
- Some styles can be inherited; the child elements automatically get the style without specifying in CSS. Ex: setting a font in `<p>` will apply to all the inline child elements in paragraphs.  
- Inheritance can be overridden. In CSS, the most specific rule is always used.  

CSS validator: https://jigsaw.w3.org/css-validator/  

### Styles
#### font family 
A priority list of the fonts to be used. If a font is not supported by the user's device, the next font will be used. Different font families:  
  - serif  
  - sans-serif  
  - monospace  
  - cursive  
  - fantasy  
```
        font-family: Verdana, Geneva, "Arial Black", sans-serif;
```
To use a new font, a web open font file (.woff) contains everything a modern browser needs to know to render the font.
Use a built-in `font-face` rule in CSS to locate the file.    
```
@font-face {
	font-family: "Emblema One";
	src: url(EmblemaOne-Regular.woff); 
}
```

#### font size
Font size specifies how much pixel is the height of the characters.  
```
        font-size: 14px;
```
Or it can specify how big of the size, relative to the parent element.
```
body { font-size: 12px; }
h1   { font-size: 150%; }
```
Or it can use a default size (x-small, small, medium, etc.)  
Suggestion: use a default size for the body, and then use a percentage of others.  
```
body  { font-size: small; }
h1    { font-size: 150%; }
h2    { font-size: 120%; }
```

#### color
It controls all foreground color, including the text and the border.  
- Specify color by color name (about 150 different color names)  
```
body { background-color: silver; }
```
- Specify color in red, green, blue values  
  - The hex code is combined with red, green and blue value, each one with 2 digits (1 byte)  
  - Usually the translation to hex code can be found in a color chart or an application like Photoshop Elements.  
  - "Web-safe colors" are more of an outdated concept since most users now have computers display millions of colors.  
```
body { background-color: rgb(80%, 40%, 0%); }
body { background-color: rgb(204, 102, 0); }

body { background-color: #cc6600; }
```

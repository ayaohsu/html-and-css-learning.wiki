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

Inheritance:  
- Some styles can be inherited; the child elements automatically get the style without specifying in CSS. Ex: setting a font in `<p>` will apply to all the inline child elements in paragraphs.  
- Inheritance can be overridden. In CSS, the most specific rule is always used.  

CSS validator: https://jigsaw.w3.org/css-validator/  
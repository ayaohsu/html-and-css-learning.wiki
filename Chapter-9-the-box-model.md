From the perspective of CSS, every element is a box, including the inline elements. Every box is made up of a **content** area along with optional **padding**, **border**, and **margin**.  
- Content: it's an area just big enough to contain the content, like text or an image.  
- Padding: it separates the content area from the border. It is transparent and has no color.  
- Border: it's a line around the padding to provide visual separation between your content and other elements.  
- Margin: it provides a way to add space between your element and other elements. It is transparent and has no color.  

Example for a `guarantee` id element:
```
#guarantee {
    border-color:        white;
    border-width:        1px;
    border-style:        dashed;
    background-color:    #a7cece;
    padding:             25px;
    padding-left:        80px;
    margin:              30px;
    margin-right:        250px;
    line-height:         1.9em;
    font-style:          italic;
    color:               #444444;
    font-family:         Georgia, "Times New Roman", Times, serif;
    background-image:    url(images/background.gif);
    background-repeat:   no-repeat;
    background-position: top left;
}
```

### Media Query
We can tailor different styles applying to different types of devices. Two ways to do this: 
1. Have different css files for different devices, and use `media` attribute in the `<link>` element to choose the appropriate css file.  
```
<link href="lounge-mobile.css" rel="stylesheet" media="screen and (max-device-width: 480px)">
<link href="lounge-pc.css" rel="stylesheet" media="screen and (min-device-width: 481px)">
```
2. In a css file, use `@media` rule to apply different styles.  
```
@media screen and (max-device-width: 480px) {
  #guarantee { margin-right: 30px; }
}

@media screen and (min-device-width: 481px) {
  #guarantee { margin-right: 250px; }
}

```
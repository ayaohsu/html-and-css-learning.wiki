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
- **Rule**: has one or more **selectors** to select which element/id to apply the **style** (ex: `font-family`)  
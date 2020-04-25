Only three image formats are commonly used on web: JPEG, PNG, and GIF.  
For photographs, JPEG is usually used, as it can represent up to 16 million different colors. It is a lossy format.  
For logo or simple image, use PNG or GIF. It is a lossless format.  

### How it works
1. The web browser request the web page html file.  
2. The browser renders the HTML, without the images yet.  
2. The browser sends a request for each image it needs to retrieve. Usually it makes requests for the multiple images at the same time.   

### <img> element
It's an inline element, with no line break. It's a void element.   
```
<img src="my_profile_picture.jpeg">
```
Only three image formats are commonly used on web: **JPEG**, **PNG**, and **GIF**.  
For photographs, JPEG is usually used, as it can represent up to 16 million different colors. It is a lossy format so it has smaller file size than the equivalent-quality of PNG.  
For logo or simple image, use PNG or GIF. It is a lossless format. They usually look better with logo than JPEG, and may have a smaller file size than JPEG format.   

### How it works
1. The web browser request the html file for the web page.  
2. The browser renders the HTML, without the images yet.  
2. The browser sends a request for each image it needs to retrieve. Usually it makes requests for the multiple images at the same time.   

### <img> element
It's an inline element, with no line break. It's a void element.   
```
<img src="my_profile_picture.jpeg" alt="profile picture">
```
Only three image formats are commonly used on web: **JPEG**, **PNG**, and **GIF**.  
For photographs, JPEG is usually used, as it can represent up to 16 million different colors. It is a lossy format so it has smaller file size than the equivalent-quality of PNG.  
For logo or simple image, use PNG or GIF. It is a lossless format. They usually look better with logo than JPEG, and may have a smaller file size than JPEG format.   

### How it works
1. The web browser request the html file for the web page.  
2. The browser renders the HTML, without the images yet.  
2. The browser sends a request for each image it needs to retrieve. Usually it makes requests for the multiple images at the same time.   

### img element
It's an inline element, with no line break. It's a void element.   
```
<img src="my_profile_picture.jpeg" alt="profile picture">
```

__width and height attributes__ tells the browser the layout of the image in pixels. 
The rule of thumb is not to have a large image to load and resize it with these properties. First it affects the loading time of the website (larger file to transfer), and secondly it takes more space in user's device. We can use a photo editing application to resize the images. And if we want to use the width and height attributes to make browsers aware how much space to reserve for the image, they should match the actual width and height of the images.  

```
Root----index.html  
      |  
      --photos  
      |  
      --thumbnails   
```
### Layouts
Most people set their browsers to somewhere between 800 - 1280 pixels wide. So around 800 pixels is a good rule of thumb for the maximum width of your images.   
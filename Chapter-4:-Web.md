__URL__ (uniform resource locator):
```
http://www.starbuzzcoffee.com/index.html  
```
- http: the __protocal__ needed to retrieve the resource. It's a simple request/response protocal    
- __website name__ 
  - server name: `www` for world wide web server, `ftp` for FTP server, etc.  
  - domain name: starbuzzcoffee.com  
- __absolute path__ for the resource web page (index.html)   

Currently `www` becomes optional because world wide web servers became the predominant traffic on the internet. More and more site does not have this server prefix.  

To represent a directory, a default file is needed. It's usually `index.html` or `default.html`. So the following all  represents the root directory:  
```
http://www.starbuzzcoffee.com/            <-- asking a directory, go to the default file
http://www.starbuzzcoffee.com             <-- asking for a server, going to the root directory default file
http://www.starbuzzcoffee.com/index.html  <-- asking for a default file
```
## Description


Following proper installation of the firewall VM (FW01), one will add a web server as well as a mail server.


***

## Web server
### Step 1
The first step is to elevate to root in order to copy the configfile. Alternatively, one can create a new file using vi if you want to configure this yourself with specific inputs. 

su - 

Password:

cp /etc/examples/httpd.conf /etc

or

vi /etc/examples/httpd.conf

server "www.example.com" {
 
 listen on * port 80
  
 root "/htdocs/www.example.com"

}

server "example.com" {
  
  listen on * port 80
  
  block return 301 "http://www.example.com$REQUEST_URI"

}

 Include additional MIME types

types {
        
       include "/usr/share/misc/mime.types"

}


***

### Step2
Following the acquisition of the configfile, create the documentroot and check the configuration. 

mkdir -p /var/www/htdocs/www.example.com

httpd -n

configuration ok


***

### Step 3
In this step, one will enable to daemon in order to start the web server.

rcctl enable httpd

rcctl start httpd



***

### Step 4
As a test, one can create a quick test file in the document root so you can view it from the web server.

vi /var/www/htdocs/www.example.com/index.html

<html>
    
    <body>

       Hello World 

    </body>

</html>


***

## Mail server
### Step 1

sd


***

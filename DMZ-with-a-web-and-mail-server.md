## Description


Following proper installation of the firewall VM (FW01), one will add a web server as well as a mail server.


***

## Web server
### Step 1
The first step is to elevate to root in order to copy the configfile. Alternatively, one can create a new file using vi if you want to configure this yourself with specific inputs. 
su - 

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


mkdir -p /var/www/htdocs/www.example.com

# httpd -n
configuration ok

rcctl enable httpd
rcctl start httpd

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

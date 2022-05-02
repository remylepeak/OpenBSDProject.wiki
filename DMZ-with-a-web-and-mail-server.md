https://www.openbsdhandbook.com/services/webserver/basic_webserver/

su - 

cp /etc/examples/httpd.conf /etc
or
server "www.example.com" {
  listen on * port 80
  root "/htdocs/www.example.com"
}

server "example.com" {
  listen on * port 80
  block return 301 "http://www.example.com$REQUEST_URI"
}

# Include additional MIME types
types {
        include "/usr/share/misc/mime.types"
}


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

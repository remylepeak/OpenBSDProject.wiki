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

### Step 2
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
First, set up the user account to perform tasks as the root. Then set up the package repository for OpenBSD, and then add the required packages. 

doas su

echo "https://cdn.openbsd.org/pub/OpenBSD" > /etc/installurl

exit

doas pkg_add opensmtpd-extras opensmtpd-filter-rspamd dovecot dovecot-pigeonhole rspamd redis


***

### Step 2
Next, you must configure OpenSMTPD so that it is listening on external interfaces. Then, create a new smtpd.conf file. 

cd /etc/mail

mv smtpd.conf smtpd.conf.default

fd


***

### Step 3
The next step is to create /etc/credentials file.

doas su

smtpctl encrypt example_password1 >> /etc/mail/credentials

smtpctl encrypt example_password2 >> /etc/mail/credentials

smtpctl encrypt example_password3 >> /etc/mail/credentials

exit


***

### Step 4
Next, one will create the virtual mail account and set security.

doas chmod 0440 /etc/mail/credentials

doas chown _smtpd:_dovecot /etc/mail/credentials

doas useradd -c "Virtual Mail Account" -d /var/vmail -s /sbin/nologin -u 2000 -g =uid -L staff vmail

doas mkdir /var/vmail

doas chown vmail:vmail /var/vmail


***

### Step 5
Create the public/private keys for OpenSMTPD

doas su

cd /etc/ssl

openssl genrsa -out private/mail.key 4096

openssl req -x509 -new -nodes -key private/mail.key -out mail.crt -days 3650 -sha256

chmod 0400 /etc/ssl/private/mail.key

exit


***

### Step 6
Test the server

doas smtpd -n

doas rcctl restart smtpd


***

### Step 7
Browse to the url to view the completed mail server. The default password is admin and the default password is 12345. 

https://webmail.example.com/?admin


***

<p>przodownik ~/b/s/openSSL (x509|✚7)$ openssl req -new -newkey rsa -nodes -out ca.csr -keyout ca.key                                                                                                          
Generating a 2048 bit RSA private key
.........................................+++
......................................+++
writing new private key to 'ca.key'

Country Name (2 letter code) [AU]:PL
State or Province Name (full name) [Some-State]:mazowieckie
Locality Name (eg, city) []:Warsaw
Organization Name (eg, company) [Internet Widgits Pty Ltd]:scalatech
Organizational Unit Name (eg, section) []:scalatech
Common Name (e.g. server FQDN or YOUR name) []:przodownik
Email Address []:przodownikR1@gmail.com

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:
An optional company name []:
przodownik ~/b/s/openSSL (x509|✚7…2)$ ls                                                                                                                                                                     
ca.csr  ca.key
przodownik ~/b/s/openSSL (x509|✚7…2)$ openssl x509 -trustout -signkey ca.key -days 3650 -req -in ca.csr -out ca.pem                                                                                        
Signature ok
subject=/C=PL/ST=mazowieckie/L=Warsaw/O=scalatech/OU=scalatech/CN=przodownik/emailAddress=przodownikR1@gmail.com
Getting Private key
przodownik ~/b/s/openSSL (x509|✚7…3)$ ls                                                                                                                                                                     
ca.csr  ca.key  ca.pem
przodownik ~/b/s/openSSL (x509|✚7…3)$  

</p>
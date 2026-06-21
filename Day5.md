**Day 5: Install Apache/Nginx**



**Apache**



sudo dnf install httpd -y

sudo systemctl enable httpd

sudo systemctl start httpd



**Nginx**

sudo dnf install nginx -y

sudo systemctl enable nginx

sudo systemctl start nginx



Hello World



**Apache:**



sudo nano /var/www/html/index.html



**Nginx:**



sudo nano /usr/share/nginx/html/index.html



Example:



<h1>Hello World from AWS EC2</h1>




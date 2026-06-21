**Day 3: Security Groups and NACL**



**Security Group**



•	Instance level firewall

•	Stateful

•	Allow rules only



**Example**



SSH → Port 22

HTTP → Port 80

HTTPS → Port 443

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_



**Network ACL (NACL)**



•	Subnet level firewall

•	Stateless

•	Supports Allow and Deny rules

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_



**Difference**



**Security Group	  NACL**

Stateful	  Stateless

Instance Level	  Subnet Level

Allow Only	  Allow \& Deny





**Practical**



•	Connect EC2 using SSH.

•	Test HTTP access.




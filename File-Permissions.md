Here are examples of code to use when adding users, changing groups, changing permission, and so on:
* # useradd bob
* # passwd bob
* # groupadd management
* # groupadd marketing
* # usermod -aG marketing bob
* # usermod -aG marketing fred
* # mkdir /marketing
* # chgrp marketing /marketing/
* # chmod g+w,o= /marketing/
* # touch /marketing/newproducts.txt
* # chown fred /marketing/newproducts.txt
* # chgrp marketing /marketing/newproducts.txt
* # chmod u=rw,g=r,o= /marketing/newproducts.tx
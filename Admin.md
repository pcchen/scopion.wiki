## Add a new user

First, add a new user on scopion head node:
````
sudo su -
useradd -m <user_name>
passwd <user_name>
````

Then, distribute the account to all nodes:
````
wwsh file resync
````

## Delete a user
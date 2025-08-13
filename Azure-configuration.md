#### Create a new user

`adduser farmer`

Give admin previliages to the user

`usermod -aG sudo farmer`

make sure the user can log into the system with ssh - set `PasswordAuthentication yes` in the below configuration file

`vi /etc/ssh/sshd_config`

`systemctl restart sshd`

`exit`

login again with new user

`ssh farmer@<server>`



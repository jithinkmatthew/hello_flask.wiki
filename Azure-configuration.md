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

Clone repo

create virtual environment

`python3 -m venv .venv`

`source .venv/bin/activate`

Install Gunicorn

`pip install gunicorn`

create wsgi configuration file

`vi wsgi.py`


```

from app import app
if __name__ == '__main__':
    app.run()

```

gunicorn --bind 0.0.0.0:5000 wsgi:app

```

Create a service

`sudo vi /etc/systemd/system/agrihire.service`

```[Unit]
Description=My Awesome Application Service
After=network.target

[Service]
User=farmer
Group=www-data
WorkingDirectory=/home/farmer/azure_flask
Environment="PATH=/home/farmer/azure_flask/.venv/bin"
ExecStart=/home/farmer/azure_flask/.venv/bin/gunicorn --workers 3 --bind unix:agrihire.sock -m 007 wsgi:app

[Install]
WantedBy=multi-user.target
```

`sudo systemctl start agrihire`

`sudo systemctl daemon-reload`

`sudo systemctl enable agrihire` : restart the service when system restart

Install nginx

`sudo apt install nginx`

configuration

`sudo vi /etc/nginx/sites-available/agrihire.conf`

```server {
    listen 80;
    server_name agrihire.eastasia.cloudapp.azure.com  www.agrihire.eastasia.cloudapp.azure.com;

    location / {
        include proxy_params;
        proxy_pass http://unix:/home/farmer/azure_flask/agrihire.sock;
    }
}
```
`sudo nginx -t`

Copy and past

```sudo ln -s /etc/nginx/sites-available/peak.conf /etc/nginx/sites-enabled/```


`sudo systemctl restart nginx`


Error Log
`sudo tail /var/log/nginx/error.log`

Give user permission
`sudo chmod 775 /home/farmer/`

















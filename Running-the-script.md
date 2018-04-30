The script has a open while(true) loop is managed by systemd with the following format:
<pre>
[Unit]
Description=mcsoh serverice

[Service]
ExecStart=/usr/bin/python  /home/deploy/mcsoh/insert.py
Restart=always
RestartSec=10
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=mcsoh
#User=deploy
#Group=seis-net
[Install]
WantedBy=multi-user.target
</pre>
To control 
sudo systemctl [disable|enable|status] mcsoh
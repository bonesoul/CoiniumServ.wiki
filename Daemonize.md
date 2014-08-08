#### How to monitor the CoiniumServ process and keet it running

For Linux, you can use [supervisor](http://supervisord.org/) to monitor CoiniumServ.

First install it with;
```
sudo apt-get install supervisor
```

Given that CoiniumServ exists in; `/home/user/CoiniumServ/bin/Release`, we have to create a new config file for CoiniumServ - `/etc/supervisor/conf.d/coiniumserv.conf`

```
[program:coiniumserv]
command=/home/user/CoiniumServ/bin/Release/CoiniumServ.exe
autostart=true
autorestart=true
```

Run supervisorctl;

```
supervisorctl
```

Make it reload the new configuration files;

```
reread
```

Let it run CoiniumServ process;

```
update
```

You can check the status of the process with;

```
status
```
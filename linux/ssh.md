### Host in this example is the IP address or domain name that you are trying to connect to assumes that your username on the remote system is the same as your username on your local system.
ssh host

### With user.
ssh user@host

### With port.
ssh user@host -p 3022

### With .pen key.
ssh -i file_name.pen user@host -p 3022

### Change sshd port.
/etc/ssh/sshd_config
  Port 22
systemctl stop sshd
systemctl start sshd

### Copy file from remote server.
scp douglasmg7@vps10092.publiccloud.com.br:/home/douglasmg7/zunka/file_name file_name

### Copy db-export dir.
$ scp -r douglasmg7@vps10092.publiccloud.com.br:/home/douglasmg7/zunka/dump .

### Copy a dir from remote server to local using scp tool.
$ scp -r -P 3022 192.168.1.100:~/code/zunka/dist/img .


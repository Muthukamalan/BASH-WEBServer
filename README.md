# Web Server in Bash Script
To understand Bash as Scripting Language we are performing hands-on Web Server Project 


#### Pre-requirement

```bash
apt update
apt install bash-builtins  # enable tee accept
```

#### Run Bash Print
```sh
chmod +x WebServer.sh

./WebServer.sh -h
./WebServer.sh -b 127.0.0.1 -p 8080 -d .
```

#### Test the Server
```bash
curl -i http://localhost:8080/healthy
```
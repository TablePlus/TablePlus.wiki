Recently, when we develop TablePlus, we have research about SSH tunneling technology. When we testing with database tools which supported ssh tunneling, we discover that your connection maybe leak until you disconnection from internet or shutdown your machine.

The leak caused by using open ssh create a tunneling. To understood what's ssh tunneling and why we need it when connection to remote database. See the diagram bellow.

Database Tool Client <-> SSH Tunneling <-> Server (Database run on this server).

Because security reason, almost hosts are disallow to connect to database from the out side of server. That's why we need to create a tunneling. The tunneling work as a middle ware transfer data between client and server over ssh. It was encrypted by ssh-keys and very secure.

Build a ssh lib is take time and hard to implement (see here, how to implement an native ssh-lib). So many tools out there are using open ssh to create a tunneling. The problem is using open-ssh out side the app the application can't manage ssh process. In some case (crashed for example) the tunneling still there. It's very danger because user didn't aware that. In an other way, some application can use the tunneling without app permission because it was created out side the app!

So how it dangerous? TBH the connection is still on your machine, and you need to know the server password to connect to database, but it's still there and can't be exploited by an other application and you didn't know that.

Let's reproduce the issues:

Step 1: Using ssh feature in PSEquel or SequelPro to create a tunneling to connect to server.

Step 2: open terminal and type `ps aux | grep ssh` you will see the tunneling like 
`/usr/bin/ssh root@<the server ip> -vNL 49205:localhost:5432 -p 22 -o ExitOnForwardFailure=yes -o ConnectTimeout=30 -o TCPKeepAlive=no -o ServerAliveInterval=60`

Step 3: force quit the app (using command + option + esc).

Step 4: Type `ps aux | grep ssh` again and you can see the ssh still there.

So what's problem. Let's connect to the server using the tunneling:

Open TablePlus and input the server info, do not using `Over SSH`
In database port, enter the port showed in ssh tunneling. In my case it is `49205`

Hit, connect button, yay connect success. The ssh is still there until you kill it or the internet was disconnect.

How do I know if a tool is using open ssh: simple type `ps aux | grep ssh` when you are using a database tool and connect to server with ssh mode.

Aware that, TablePlus has been implement it own ssh lib with (https://libssh.org) and secure the port. That's why you can't see the ssh tunneling in terminal. Because TablePlus implement it own so it can control number of connection though the ssh. TablePlus only accept the connect by the app and disallow connect out side the app.
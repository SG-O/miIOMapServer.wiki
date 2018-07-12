## Requirements
Before you can start with the installation, you must have ssh access to your vacuum. The easiest way to achieving this is to follow the [rooting instructions in the dustcloud wiki](https://github.com/dgiese/dustcloud/wiki/VacuumRobots-manual-update-root-Howto).

You will also need a ssh client [like Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) and a SCP client [like WinSCP](https://winscp.net/eng/index.php).

## Basic
SSH into your vacuum.

Create a new directory for the server executable:

```Shell
cd /mnt/data/
mkdir server
cd server
```

Download the latest release: https://github.com/SG-O/miIOMapServer/releases (miioMapServer-x.x.x.tar.gz).

Upload the file to your vacuum (/mnt/data/server) using a tool like WinSCP.

Extract the executable and delete the archive:

```Shell
cd /mnt/data/server/
tar -zxvf miioMapServer-x.x.x.tar.gz
chmod +x miioMapServer
rm miioMapServer-x.x.x.tar.gz
```

Now you can check if the file has been installed correctly:

```Shell
./miioMapServer -?
```

To run the server execute:
```Shell
./miioMapServer
```
All parameters are optional. You can simply start the server without specifying any!
## Advanced
If you want to install the server as a service do the following:

Download the init.d script: https://github.com/SG-O/miIOMapServer/releases/download/0.1.0/mapServer

Upload the file to your vacuum (/etc/init.d) using a tool like WinSCP.

Make the file executable:

```Shell
cd /etc/init.d/
chmod +x mapServer
```

Now you can start the server with the command `service mapServer start` and stop it with `service mapServer stop`.

To start the server automatically run the following command:

```Shell
update-rc.d mapServer defaults
```
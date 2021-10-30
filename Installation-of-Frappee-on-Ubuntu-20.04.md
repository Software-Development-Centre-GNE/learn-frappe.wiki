If you don't have access to Ubuntu 20.04, (Focal Fossa) then read [LinkToCome](PageWillBeAdded). After getting a access to freshly installed Ubuntu 20.04, follow  instructions from [https://larrydevops.com/erpnext/how-to-install-frappe-framework-bench-on-ubuntu-20-04-lts-focal-fossa/](https://larrydevops.com/erpnext/how-to-install-frappe-framework-bench-on-ubuntu-20-04-lts-focal-fossa/). Before proceeding with the installation, read below, and  keep in mind  while performing installation of Frappe, and come here again if needed.

### Tips

1. Go through all instructions, before executing any command. There might be some tip or advice or warning below command, you may be in trouble if you miss that.
1. Make sure command is executive successfully. For that read the outcome of all results. If any issue found, solve that issue, before proceeding.
1. In step `Secure your MariaDB Server` follow the base tutorial, and not the on-screen instructions. Don't keep `root` password blank, give it some strong value and remember it.
1. For step `Install Node Version Manager (NVM)`, for us, .bashrc was updated so manual edit was not needed.
1. Rather than closing of terminal window and open a new, do `source ~/.bashrc`. 

### Command log

Log of commands used.

```
cd
sudo apt-key adv --fetch-keys 'https://mariadb.org/mariadb_release_signing_key.asc'
sudo add-apt-repository 'deb [arch=amd64] http://mariadb.mirror.globo.tech/repo/10.5/ubuntu focal main'
sudo apt-get update -y && sudo apt-get upgrade -y
sudo apt install git curl libffi-dev python3-minimal build-essential python3-distutils python3-setuptools python3-pip python3-testresources libssl-dev wkhtmltopdf redis mariadb-server mariadb-client  -y 
sudo mysql_secure_installation
cp /etc/mysql/my.cnf .
sudo nano  /etc/mysql/my.cnf 
sudo systemctl restart mysql
sudo systemctl status mysql
sudo mysql -u root -p
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash
```

After nvm is installed, you need to close your terminal and open another one. 

```
nvm install 14
npm install -g yarn
sudo pip3 install frappe-bench
bench init frappe-bench
cd frappe-bench/
bench start
```

In a new terminal

```
cd
cd frappe-bench/
bench new-app lib_man
bench new-site hs.rai
bench --site hs.rai install-app lib_man
```


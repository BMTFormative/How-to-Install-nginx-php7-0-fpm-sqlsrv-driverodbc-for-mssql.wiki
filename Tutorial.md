### ### ### ### ### ### ### ### ### ### ### ### DEBIAN 9 STRETCH### ### ### ### ### ### ### ### ### ### ### ### ### ### 
### ### ۱- How to activate SSH 

Disabling Password Authentication
1-- Nano etc/ssh/sshd_config
2-- Change the ligne “#PermitRootLogin Prohibit-password” To “PermitRootLogin Yes”
3-- Service SSH restart

### ### ۲- How to Install nginx 

1-- nano etc/apt/source.list
2-- Copy these lines
    deb http://ftp.fr.debian.org/debian/ stretch main
    deb-src http://ftp.fr.debian.org/debian/ stretch main
    deb http://security.debian.org/debian-security stretch/updates  main contrib
    deb-src http://security.debian.org/debian-security stretch/updates main contrib
    deb http://ftp.fr.debian.org/debian/ stretch-updates main contrib
    deb-src http://ftp.fr.debian.org/debian/ stretch-updates main contrib
3-- apt-get update
4-- apt-get install nginx
5-- (Optional)service nginx status

### ### ۳- How to Install PHP7.0-FPM 

1-- apt-get install php7.0-fpm
2—apt-get -y install mcrypt php7.0-mcrypt php-mbstring php-pear php7.0-dev

### ### ٤- How to Install Driver connect PHP to MSSQL 

1-- pecl install sqlsrv
2-- pecl install pdo_sqlsrv
3- Download the two files ( “ 30-pdo_sqlsrv.ini ” & “ 20-sqlsrv.ini ” ) from this URL https://github.com/Microsoft/msphpsql/releases
4-- Copy these files in “ etc/php/7.0/fpm/conf.d ” 
5 – echo extension=pdo_sqlsrv.so >> `php --ini | grep "Scan for additional .ini files" | sed -e "s|.*:\s*||"`/30-pdo_sqlsrv.ini

### ### ٥ - How to install Microsoft ODBC Driver 17 For SQL server

1-- apt-get install sudo 
2-- apt-get install curl
3-- curl https://packages.microsoft.com/keys/microsoft.asc | apt-key add - 
4-- curl https://packages.microsoft.com/config/debian/9/prod.list > /etc/apt/sources.list.d/mssql-release.list 
5-- Apt-get install apt-transport-https
5-- Apt-get update
6-- sudo ACCEPT_EULA=Y apt-get install msodbcsql17 
sudo ACCEPT_EULA=Y apt-get install mssql-tools 
echo 'export PATH="$PATH:/opt/mssql-tools/bin"' >> ~/.bash_profile 
    echo 'export PATH="$PATH:/opt/mssql-tools/bin"' >> ~/.bashrc 
    source ~/.bashrc 
8-- (Optional :: for unixODBC development headers ) 
    sudo apt-get install unixodbc-dev 

### ### ### ### ###  ### ### ### DEBIAN 9 STRETCH### ### ### ### ### ### 
#  ۱- How to activate SSH 

Disabling Password Authentication
1. -- Nano etc/ssh/sshd_config
1. -- Change the ligne “#PermitRootLogin Prohibit-password” To “PermitRootLogin Yes”
1. -- Service SSH restart

# ۲- How to Install nginx 

1. -- nano etc/apt/source.list
1. -- Copy these lines
1.     deb http://ftp.fr.debian.org/debian/ stretch main
1.     deb-src http://ftp.fr.debian.org/debian/ stretch main
1.     deb http://security.debian.org/debian-security stretch/updates  main contrib
1.     deb-src http://security.debian.org/debian-security stretch/updates main contrib
1.     deb http://ftp.fr.debian.org/debian/ stretch-updates main contrib
1.     deb-src http://ftp.fr.debian.org/debian/ stretch-updates main contrib
1. -- apt-get update
1. -- apt-get install nginx
1. -- (Optional)service nginx status

#  ۳- How to Install PHP7.0-FPM 

1. -- apt-get install php7.0-fpm
1. —apt-get -y install mcrypt php7.0-mcrypt php-mbstring php-pear php7.0-dev

#  ٤- How to Install Driver connect PHP to MSSQL 

1. -- pecl install sqlsrv
1. -- pecl install pdo_sqlsrv
1. - Download the two files ( “ 30-pdo_sqlsrv.ini ” & “ 20-sqlsrv.ini ” ) from this URL https://github.com/Microsoft/msphpsql/releases
1. -- Copy these files in “ etc/php/7.0/fpm/conf.d ” 
1.  – echo extension=pdo_sqlsrv.so >> `php --ini | grep "Scan for additional .ini files" | sed -e "s|.*:\s*||"`/30-pdo_sqlsrv.ini

#  ٥ - How to install Microsoft ODBC Driver 17 For SQL server

1. -- apt-get install sudo 
1. -- apt-get install curl
1. -- curl https://packages.microsoft.com/keys/microsoft.asc | apt-key add - 
1. -- curl https://packages.microsoft.com/config/debian/9/prod.list > /etc/apt/sources.list.d/mssql-release.list 
1. -- Apt-get install apt-transport-https
1. -- Apt-get update
1. -- sudo ACCEPT_EULA=Y apt-get install msodbcsql17 
1. -- sudo ACCEPT_EULA=Y apt-get install mssql-tools 
1.     echo 'export PATH="$PATH:/opt/mssql-tools/bin"' >> ~/.bash_profile 
1.     echo 'export PATH="$PATH:/opt/mssql-tools/bin"' >> ~/.bashrc 
1.     source ~/.bashrc 
1. -- (Optional :: for unixODBC development headers ) 
1. -- sudo apt-get install unixodbc-dev 

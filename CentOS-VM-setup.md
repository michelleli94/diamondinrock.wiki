# Start up CentOS VM
# Enable EPEL repo
sudo yum install epel-release  

# Ready development environment
yum groupinstall development  
yum install zlib2-devel openssl-devel sqlite-devel bzip2-devel python-devel openssl-devel openssl-perl libjpeg-turbo libjpeg-turbo-devel zlib-devel giflib ncurses-devel gdbm-devel xz-devel tkinter readline-devel tk tk-devel kernel-headers glibc libpng gcc-c++  

# Get the python version you would like to install that supports Django version
* For example, 3.3.5  
wget 'http://www.python.org/ftp/python/3.3.5/Python-3.3.5.tgz'  
tar -xzf 'Python-3.3.5.tgz'  
cd ./Python-3.3.5  
CXX=g++ ./configure --enable-shared --quiet  
make  
make altinstall  
ln -s /usr/local/bin/python3.3 /usr/bin/python3.3  
echo "/usr/local/lib/python3.3" > /etc/ld.so.conf.d/python33.conf  
echo "/usr/local/lib" >> /etc/ld.so.conf.d/python33.conf  

# (Optional) download apache
yum install httpd mod_ssl httpd-devel  

# (Optional) compile mod_wsgi if necessary
wget "https://github.com/GrahamDumpleton/mod_wsgi/archive/4.2.8.tar.gz"  
tar -xzf '4.2.8.tar.gz'  
cd ./mod_wsgi-4.2.8  
./configure --with-python=/usr/local/bin/python3.3  
make  
make install  

# install virtualenv
install python-pip  
pip install virtualenv  

# create virtualenv
* With the python version you like, for example python2.7  
mkdir ~/newproject  
cd ~/newproject  
virtualenv newenv --python=python2.7  

# activate the virtualenv
source newenv/bin/activate  

# install django
pip install django  

# check django version
django-admin --version  

# deactivate the virtualenv
deactivate  

# start a new project
django-admin startproject projectname  

# to bootstrap the database
python manage.py migrate  

# to create the admin user
python manage.py createsuperuser  

# start the server
**MAKE SURE THAT THE FIREWALL RULE DOES NOT BLOCK ACCESS TO port 8000,  **
otherwise it will NOT be accessible outside of the VM  
python manage.py runserver 0.0.0.0:8000  

# start the app
python manage.py startapp polls  

# follow tutorial for more practices on how to use Django  
https://docs.djangoproject.com/en/1.8/intro/tutorial01/  

# MySQL
* Follow instructions in http://dev.mysql.com/doc/refman/5.7/en/linux-installation-yum-repo.html  

## install repo
yum localinstall  mysql57-community-release-el6-7.noarch.rpm  

## install mysql community server
yum install mysql-community-server  

## install mysql-devel so that you can download and compile mysql-python in virtualdev environment
yum install mysql-devel  

## start mysql server with default config
service mysqld start  

## find temporary root password for mysql
grep 'temporary password' /var/log/mysqld.log  

## use mysql client to change root password
mysql -uroot -p  
ALTER USER 'root'@'localhost' IDENTIFIED BY 'MyNewPass4!';  

## start virtualdev
pip install MySQL-python  

## change Django project setting
DATABASES = {  
    'default': {  
        'ENGINE': 'django.db.backends.mysql',   
        'NAME': 'DB_NAME',  
        'USER': 'DB_USER',  
        'PASSWORD': 'DB_PASSWORD',  
        'HOST': 'localhost',   # Or an IP Address that your DB is hosted on  
        'PORT': '3306',  
    }  
}  

## migrate again with new setting
python manage.py migrate  

## create the supseruser so that it is available in MySQL database
python manage.py createsuperuser  

## start up the server
python manage.py runserver 0.0.0.0:8000  
// This is an step-by-step install howto for Ubuntu 14.04LTS. Vim (vi) commands can be changed to whatever editor you like.  
// Lines starts with % are commands, which you run (without %).   
// `Line or block` codes are what you add/change in configuration files.   

//Start  
% sudo su

// Optinal. Make vi behave  
% vi /root/.vimrc

// add  
`set term=linux`  

// Check if the multiverse repository is enabled  
% vi /etc/apt/sources.list  

//Check this line   
`deb http://eu-west-1.ec2.archive.ubuntu.com/ubuntu/ trusty main multiverse` 
  
% apt-get update  
  
// Install packages  
% apt-get install apache2-mpm-worker libapache2-mod-fastcgi libapache2-mod-python php5-fpm php5 postgis php5-pgsql php5-mapscript php5-curl python-mapscript gdal-bin python-paste python-flup python-imaging git php5-memcache memcached php5-gd python-boto php5-cli unzip postgresql-9.3-postgis-2.1 postgresql-contrib-9.3 python-software-properties rng-tools apache2-utils osm2pgsql    
  
// Activate Apache2 modules  
% a2enmod rewrite headers expires include actions fastcgi alias cgid   

// Setup PHP  
% vi /etc/php5/fpm/php.ini  
  
// Add  
`extension=php_mapscript.so`     

// Clone GC2  
% cd /var/www/  
% git clone http://github.com/mapcentia/geocloud2.git   
  
% vi /etc/php5/fpm/pool.d/www.conf  
// Make sure that these two lines are not comment out
<pre>listen.owner = www-data    
listen.group = www-data</pre>  

// Change the default virtual host.   
% vi /etc/apache2/sites-enabled/000-default.conf    
//Delete all and add
<pre>
&lt;VirtualHost *:80&gt;
   DocumentRoot /var/www/geocloud2/public
   &lt;FilesMatch &quot;.(ico|jpg|jpeg|png|gif|js|css|swf)$&quot;&gt;
        ExpiresDefault &quot;access plus 2 day&quot;
   &lt;/FilesMatch&gt;
   FileETag none
   &lt;Directory /&gt;
        AllowOverride All
        Require all granted
   &lt;/Directory&gt;
   &lt;Directory /var/www/geocloud2/public&gt;
        AllowOverride All
        Require all granted
        Options -Indexes
   &lt;/Directory&gt;
   &lt;IfModule mod_fastcgi.c&gt;
        AddHandler php5-fcgi .php
        Action php5-fcgi /php5-fcgi
        Alias /php5-fcgi /usr/lib/cgi-bin/php5-fcgi
        FastCgiExternalServer /usr/lib/cgi-bin/php5-fcgi -socket /var/run/php5-fpm.sock -pass-header Authorization -idle-timeout 10000
   &lt;/IfModule&gt;
   &lt;IfModule mod_python.c&gt;
        AddHandler python-program .py
        PythonHandler TileCache.Service
        PythonPath &quot;['/var/www/geocloud2/public/cgi'] + sys.path&quot;
   &lt;/IfModule&gt;
&lt;/VirtualHost&gt;
</pre>

// Copy configurations files  
% cp /var/www/geocloud2/app/conf/App.php.dist /var/www/geocloud2/app/conf/App.php  
% cp /var/www/geocloud2/app/conf/Connection.php.dist /var/www/geocloud2/app/conf/Connection.php  
% cp /var/www/geocloud2/app/conf/hosts.php.dist /var/www/geocloud2/app/conf/hosts.php   

// Restart Apache and PHP  
% service apache2 restart  
% service php5-fpm restart
  
% vi /etc/postgresql/9.3/main/pg_hba.conf  
// Change section
<pre>
# Database administrative login by Unix domain socket  
local   all         postgres                         trust  
local   all         root                             trust  

# TYPE  DATABASE    USER        CIDR-ADDRESS          METHOD  
  
# "local" is for Unix domain socket connections only  
local   all         all                              trust  
# IPv4 local connections:  
host    all         all         127.0.0.1/32         trust  
# IPv6 local connections:  
host    all         all         ::1/128               md5 
</pre> 

% service postgresql restart  

% createdb template_geocloud -T template0 -E UTF8 -l en_US.UTF-8 -U postgres   
% psql template_geocloud -c "create extension postgis" -U postgres  
% psql template_geocloud -c "create extension pgcrypto" -U postgres    
% createdb mapcentia -U postgres

// Connect with psql and create user table  
% psql mapcentia -U postgres  
<pre>
CREATE TABLE users
(
  screenname character varying(255),
  pw character varying(255),
  email character varying(255),
  zone character varying,
  parentdb varchar(255),
  created timestamp with time zone DEFAULT ('now'::text)::timestamp(0) with time zone 
);
</pre>

// Make dirs writeable for apache  
% chown www-data:www-data /var/www/geocloud2/app/tmp/   
% chown www-data:www-data /var/www/geocloud2/app/wms/mapfiles/  
% chown www-data:www-data /var/www/geocloud2/app/wms/cfgfiles/  
% chown www-data:www-data /var/www/geocloud2/public/logs  

// Call this URL in your browser  
http://[myserver]/install/dbs.php  

// And install GC2 in the "template_geocloud" database  
  
// Run the migration script  
% cd /var/www/geocloud2/app/conf/migration/ && ./run  
  
% vi /usr/share/proj/epsg  
// Add  
`<900913>      +proj=merc +a=6378137 +b=6378137 +lat_ts=0.0 +lon_0=0.0 +x_0=0.0 +y_0=0 +k=1.0 +units=m +nadgrids=@null +no_defs <>`  
    
//Install the software for static maps   
% wget http://sourceforge.net/projects/wkhtmltopdf/files/0.12.2.1/wkhtmltox-0.12.2.1_linux-trusty-amd64.deb  
% dpkg -i wkhtmltox-0.12.2.1_linux-trusty-amd64.deb
    
// You can choose between two Java JDKs: Oracle JDK and OpenJDK  
//OPTION 1: Oracle JDK *recommended*  
% add-apt-repository ppa:webupd8team/java  
% apt-get update   
% apt-get install oracle-jdk7-installer   
% vi /etc/environment  
//Add  
`JAVA_HOME=/usr/lib/jvm/java-7-oracle`  
  
//OPTION 2: OpenJDK  
% apt-get install java7-runtime-headless  
% apt-get -f install   
   
// Get and install Elasticsearch (Check which version is newest)  
% wget https://download.elasticsearch.org/elasticsearch/elasticsearch/elasticsearch-1.1.1.deb  
% dpkg -i elasticsearch-1.1.1.deb  
% update-rc.d elasticsearch defaults 95 10  

// Restart the services, so you are sure they are running  
% service apache2 restart  
% service php5-fpm restart  
% service elasticsearch restart  
% service postgresql restart  

// You can password protect the access to the signup page, so everybody can't create new data bases  
// 'username' is the wanted user name  
% htpasswd -c /var/www/geocloud2/app/conf/apasswords username   
% vi /var/www/geocloud2/public/user/signup/.htaccess

// Add (remember to change 'username')
<pre>AuthType Basic  
AuthName "Restricted Access"  
AuthUserFile /var/www/geocloud2/app/conf/apasswords  
Require user username</pre>   

// OPTIONAL. Install NodeJS and Grunt  
  
% apt-get install npm  
% npm install -g grunt-cli  
% ln -s /usr/bin/nodejs /usr/bin/node  
% cd /var/www/geocloud2   
% npm install  
  
// If you're runing a production server you can process the HTML, so combined and minified CSS and JavaScript are loaded instead of the development versions.  
  
% cd /var/www/geocloud2  
% grunt production
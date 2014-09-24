// This guide for Ubuntu 14.04. It may work down to Raring  

% sudo su  
  
% sudo apt-get update  
  
% apt-get install php5-dev php-pear g++ build-essential   
  
// Keep the file /etc/php5/fpm/pool.d/www.conf when prompt   
// VERY IMPORTANT! This will upgrade fpm-php and may leave php misconfigured.  So hurry up and edit /etc/php5/fpm/pool.d/www.conf  
  
% vi /etc/php5/fpm/pool.d/www.conf
  
// Uncomment  
<pre>
listen.owner = www-data  
listen.group = www-data
</pre>  

% service php5-fpm restart  
  
% pecl install rar  
  
% vi /etc/php5/fpm/php.ini 
   
// Add  
`extension=rar.so`  
  
% service php5-fpm restart  

// Get and compile libecwj  
% wget http://mirror.ovh.net/gentoo-distfiles/distfiles/libecwj2-3.3-2006-09-06.zip 
   
% unzip libecwj2-3.3-2006-09-06.zip  

% wget http://trac.osgeo.org/gdal/raw-attachment/ticket/3162/libecwj2-3.3-msvc90-fixes.patch  
  
% patch -p0< libecwj2-3.3-msvc90-fixes.patch  

% wget http://osgeo-org.1560.x6.nabble.com/attachment/5001530/0/libecwj2-3.3-wcharfix.patch  
  
% wget http://trac.osgeo.org/gdal/raw-attachment/ticket/3366/libecwj2-3.3-NCSPhysicalMemorySize-Linux.patch  
    
%cd libecwj2-3.3/  
  
% patch -p0< ../libecwj2-3.3-NCSPhysicalMemorySize-Linux.patch  
  
% patch -p1< ../libecwj2-3.3-wcharfix.patch  
  
% ./configure  
% make  
% make install  
  
% vi /etc/apt/sources.list  
  
// Add (raring is for libgdal-ecw-src)  
<pre>
deb http://ppa.launchpad.net/ubuntugis/ubuntugis-unstable/ubuntu trusty main  
deb http://ppa.launchpad.net/ubuntugis/ubuntugis-unstable/ubuntu raring main  
deb-src http://ppa.launchpad.net/ubuntugis/ubuntugis-unstable/ubuntu raring main
</pre>  
  
% apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 314DF160  
  
% sudo apt-get update  
% sudo apt-get install gdal-bin libgdal-ecw-src  
% sudo gdal-ecw-build /usr/local  
% sudo ldconfig  
% sudo mkdir /usr/lib/gdalplugins/1.11  
% sudo cp /usr/lib/gdalplugins/1.10/gdal_ECW_JP2ECW.so /usr/lib/gdalplugins/1.11  
% sudo service php5-fpm restart  
  
// Check if ECW is supported  
% gdalinfo --formats | grep -i ecw  


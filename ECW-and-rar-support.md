sudo apt-get install php5-dev php-pear g++ build-essential  
// Keep the file /etc/php5/fpm/pool.d/www.conf when prompt  
  
sudo vi /etc/php5/fpm/pool.d/www.conf
  
// Uncomment  
`listen.owner = www-data  
listen.group = www-data` 

sudo service php5-fpm restart  
  
sudo pecl install rar  
  
sudo vi /etc/php5/fpm/php.ini 
   
// Add  
`extension=rar.so`  
  
sudo service php5-fpm restart  

wget http://mirror.ovh.net/gentoo-distfiles/distfiles/libecwj2-3.3-2006-09-06.zip 
   
unzip libecwj2-3.3-2006-09-06.zip  

wget http://trac.osgeo.org/gdal/raw-attachment/ticket/3162/libecwj2-3.3-msvc90-fixes.patch  
  
patch -p0< libecwj2-3.3-msvc90-fixes.patch  

wget http://osgeo-org.1560.x6.nabble.com/attachment/5001530/0/libecwj2-3.3-wcharfix.patch  
  
wget http://trac.osgeo.org/gdal/raw-attachment/ticket/3366/libecwj2-3.3-NCSPhysicalMemorySize-Linux.patch  
cd libecwj2-3.3/  
  
patch-p0< ../libecwj2-3.3-NCSPhysicalMemorySize-Linux.patch  
  
patch-p1< ../libecwj2-3.3-wcharfix.patch  
  
./configure  
make  
sudo make install  

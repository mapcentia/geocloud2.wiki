//GeoServer is not a part of the GC2 stack. But you may want to use GeoServer to expose the PostGIS data.   
//Here follows a guide on how to install GeoServer on Ubuntu 12.04LTS.  
//This guide assumes that you have installed Orcale JDK  

//Install Tomcat  
% apt-get install tomcat7 tomcat7-admin  
  
% vi /etc/default/tomcat7  
//Add  
`JAVA_HOME=/usr/lib/jvm/java-7-oracle`  
`TOMCAT7_Security=no`  
  
% vi /usr/share/tomcat7-admin/manager/WEB-INF/web.xml    
//Change these to a bit higher number. The GeoServer file size is just above 50mb  
`<max-file-size>52428800</max-file-size>`  
`<max-request-size>52428800</max-request-size>`  
  
% vi /var/lib/tomcat7/conf/tomcat-users.xml  
  
// Add inside &lt;users /&gt;  
<pre>&lt;role rolename=&quot;admin&quot; /&gt;  
&lt;role rolename=&quot;manager-gui&quot; /&gt;  
&lt;role rolename=&quot;tomcat&quot; /&gt;  
&lt;user username=&quot;Replace_With_Username&quot; password=&quot;Replace_With_Password&quot; roles=&quot;admin,manager-gui,tomcat&quot; /&gt;</pre>  
  
% service tomcat7 restart
  
// Get Web Archive (WAR file) from  http://geoserver.org/display/GEOS/Stable  
// Call this in a web browser   
http://[your_server_address]:8080/manager/html
  
// From the gui click: "Select WAR file to upload" and find the *.war file inside the downloaded package.  
  
// Call your newly installed GeoServer  
http://[your_server_address]:8080/geoserver/web/  

// Better remove the roles from /var/lib/tomcat7/conf/tomcat-users.xml agian, so nobody can login to the Tomcat admin page   
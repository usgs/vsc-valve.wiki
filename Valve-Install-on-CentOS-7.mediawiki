* Install Java 8 if not already there 
* Install tomcat
** yum install tomcat*
** systemctl start tomcat
** systemctl enable tomcat
** edit /usr/share/tomcat/conf/tomcat-users.xml 
*** add admin user
*** add user for access (optional)
** open up firewall
*** firewall-cmd --permanent --zone=public --add-service=http
*** firewall-cmd --permanent --zone=public --add-port=8080/tcp
*** firewall-cmd --reload
** Make sure tomcat is running (e.g. http://localhost:8080)
* Install Valve
** Easy way is to deploy through manager app (under Deploy -> WAR file to deploy)
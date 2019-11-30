# Mysql setup
#Login mysql as root,run sql command as follows:<br>
<br>
create database bigdnseed;<br>
grant all privileges on bigdnseed.* to bigdnseed@localhost identified by 'bigdnseed';<br>
flush privileges;<br>
<br>
#then,quit from mysql prompt:<br>
quit<br>
<br>
#Finally,run command for restarting mysql service on terminal:<br>
service mysql restart<br>
<br>
# Run
bigdnseed

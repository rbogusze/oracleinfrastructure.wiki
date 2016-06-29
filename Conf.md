This little project was born out of a frustration regarding changes in the database init file. Usually when there is a change to the plain text init file the previous version is stored for the rollback purposes and just to make it clear that something was changed. With large DBA teams the procedures are not always followed, which makes me want to be certain how exactly certain files looked like at certain times.

Then I added SQL output from queries like segment stats - to see the growth and from dba_tables to see when the stats were gathered.

Very simplistic, just stores the files in local CVS repository.

Install CVS server as described in promon wiki

=$ mkdir conf_repo=

Add conf_repo to local CVS

=$ cvs co -d conf_repo conf_repo=

Install ViewVC to visualise the CVS repository
#+begin_example
http://www.viewvc.org/faq.html#installation

Login to orainf as root
# yum install viewvc rcs
or
# rpm -i viewvc-1.1.22-1.el5.rf.noarch.rpm


# cd /etc/httpd/conf
# cp httpd.conf httpd.conf_before_viewvc_`date -I`

# cd /etc/viewvc
# vim /etc/viewvc/viewvc.conf
# diff viewvc.conf viewvc.conf_org
96c96
< cvs_roots = cvsroot: /home/cvs
---
> #cvs_roots =

Uncomment the sample configuration
# vim /etc/httpd/conf.d/viewvc.conf

Add apache to cvs group
# vi /etc/group
cvs:x:54323:apache

# chmod g+rx /home/cvs
# /etc/init.d/httpd restart

http://logwatch/viewvc/
#+end_example

Checkout the main project files

=$ svn checkout https://github.com/rbogusze/oracleinfrastructure/trunk/oi_conf=

OK, the destination init file can be stored under:
ldap 'orainfDbInitFile' 

Add orainf to cvs group to permanently remove files from repository
# usermod -a -G cvs orainf
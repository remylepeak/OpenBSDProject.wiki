## Description


Create a hardening guide for OpenBSD using 30 controls from the CIS benchmark for the respective OS. 

***

## Hardening Security Options: 

****Hide_uids:****
This hides any/all processes that are running as separate users in order to prevent any unprivileged users from seeing the processes that are running. This prevents information leakage among other things. 

****Hide_gids:****
This hides any/all processes that are running as separate groups in order to prevent any unprivileged users from seeing the processes that are running by other groups. This prevents information leakage among other things. 

****Hide_jail:****
This hides any processes running in jails to prevent unprivileged users to see any/all processes running inside jails. A jail is a result of partition on a FreeBSD OS that has split into many independent mini-systems that all share the same kernel. 

****Read_msgbuf:****
This disables the kernel log buffer to prevent unprivileged users from being able to read the kernel log message through the buffer by using dmesg(8). 

****Proc_debug:****
This allows for many debugging facilities to be disabled, which prevents unprivileged users from a variety of debugging services. 

****Random_pid:****
This randomizes the PID of newly created processes. 

****Clear_tmp:****
This cleans up the /tmp folder upon boot

****Disable_syslogd:****
This disables the open syslogd network socket, which prevents the daemon from listening from incoming requests on port 514. 

****Disable_sendmail:****
This disables the sendmail mail transport agent, if you do not want any mail sent between servers which can cause security issues. 

****Secure_console:****
This is a secure measure that will request for the root password when entering single-mode. 

****echo 'kern.coredump=0' >> /etc/sysctl.conf:****
This command disables core dumps, which often contains a lot of sensitive data that also consumes a large amount of disk space. 


## Hardening SSH Options:

****security/denyhosts:****
This works with jaild ssh and host sshd without firewall access, which in turn will block ssh access. 

****security/sshguard-pf:****
This protects hosts from brute force and other ssh attacks using pf.

****security/sshguard-ipfw:****
This protects hosts from brute force and other ssh attacks using ipfw.

****security/sshguard-ipfilter:****
This will block and/all SSH login attempts that are abusive in any way, such as brute force or repeated attacks, for example.

****security/sshit:****
This will check for SSH/FTP brute force logins and block any given found IP addresses. 

****Echo ‘sshd_enable=”YES”’ >> /etc/rc.conf:****
This will enable ssh on boot.

****Ssh-keygen:****
This will create a public keypair which will be useful for encryption to prevent unprivileged users from reading the raw feed.


## Hardening Enabled Service Options:

****Local_unbound:****
This enables the DNS local unbound, which is necessary for a local cache forwarding resolver. 

****Sshd:****
The Secure Shell daemon is used for remote access using an encrypted connection, and only necessary if remote logins are required. 

****moused:****
Will enable or disable the use of a mouse in the command-line system console. 

****powerd:****
This controls the system power utility as well as energy saving. 

****dumpdev:****
This enables crash dumps which is useful when debugging issues, which is why this should always be enabled for examining crash dumps. 


## Hardening Logging Options:

****security/aide:****
Stands for Advanced Intrusion Detection Environment, which acts as a replacement for tripwire. Tripwire is a file integrity checker for UNIX-like systems. 

****security/integrit:****
This is a similar tool/program to tripwire and aid, which helps you determine whether or not an intruder has modified the OS system in any way. 
security/tripwire
This a tool that can aid admins or privileged users by monitoring a designated set of files for any sort of changes or edits. 

****security/logcheck:****
This helps spot problems and security violations automatically, and will send the summary of the results to you via whatever email is configured with FreeBSD. This will go through the logs for a given period of time to make a report in the areas that are selected. 

****sysutils/vlock:****
This is a utility that locks the terminal and can only be unlocked with the user’s password or the root password. 

****ftpd/inetd_information:****
printf "daemon.debug\t\t\t\t/var/log/daemon.log\n" \ >> /etc/syslog.conf 
touch /var/log/daemon.log 
chown root:wheel /var/log/daemon.log 
chmod 600 /var/log/daemon.log

****Log_permissions:****
chmod g-w,o-r /var/log/* && chmod a+r /var/log/wtmp


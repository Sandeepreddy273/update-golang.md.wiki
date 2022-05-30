1. Ansible is the Python dependency as it built in Python 
2. Available in RHEL, Debian, CentOS, Oracle linux
3. Can be used for onprem data centre & Cloud servers

Example: We have to Install a software in 100linux servers which has 25fedora, 25Ubuntu, 25Centos, 25Redhat

Solution: We have to write play books in host and mention all private IP addresses of each category OS and run

# Adavatages

1. Very consistent and light weight and no constraints regarding the OS or underlying H.W (i.e., less coding)
2. Doesn't require any special system admin Skills to install and use it(yaml)
3. Secure less due to agent less capability and open source SSH security features
4. Push mechanism (if we have multiple servers then it will push notifications for updates in al devices where as `CHEF` doesn't have this feature

# Disadvantages

1. 
2. 

1. create one router to any model -> go to the cli and enable the previledge mod and go to the global configure with this command:
configure terminal

or using the short cut key conf t

2. start to set the hostname command:
hostname R1

3. add the previledge password to protect it by putting this command:
enable password CCNA and then exit it twice

if enter password wrong for 3 times it will be bad secrets

4. view the password in the running config by running this command in the previledge mod
show running-config
or use the short command sh run

5. set encryption to the password
using the command from the global config mod
conf t 
and run this command 
service password-encryption

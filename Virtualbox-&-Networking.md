```
sudo mount -t vboxsf <host folder> <guest folder>

Ex 
cd Desktop     //share folder is in Desktop
sudo mount -t vboxsf Transmit share
```

### vsftpd
```
sudo service vsftpd restart

if write enable denied
    in /etc/vsftpd.conf
    uncomment write_enable=YES
```

### port forwarding
[tutorial] (https://www.youtube.com/watch?v=YhcXd74xF3Q)

```
settings --> Network --> Nat --> Advance ---> port forwarding

TCP       |     host port 2222      |  guest port 22   |

Then in WinSCP
    host 127.0.0.1    
    sftp        
    username  
    password  
```

### using host net
![host](https://github.com/abdulmukit98/os/blob/master/icons/wifi.PNG)

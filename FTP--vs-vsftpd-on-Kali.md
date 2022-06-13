FTP is already installed in a kali as a client, however, per Wikipedia, vsftpd, which is (or very secure FTP daemon),[[1]](https://en.wikipedia.org/wiki/Vsftpd#cite_note-1) is an [FTP](https://en.wikipedia.org/wiki/File_Transfer_Protocol) server for [Unix-like](https://en.wikipedia.org/wiki/Unix-like) systems, including [Linux](https://en.wikipedia.org/wiki/Linux), needs to be installed for external host to FTP to the local host or the remote host need to have the server running for the local host to FTP into. The host initiating the FTP connection doesn't need to have the server running to connect as it's is a client. FTP is built on a client–server model.

# is vsftpd installed?

┌──(kali㉿kali)-[~/Desktop]
**└─$ ftp localhost**

Trying [::1]:21 ...
ftp: Can't connect to `::1:21': Connection refused
Trying 127.0.0.1:21 ...
ftp: Can't connect to `127.0.0.1:21': Connection refused
ftp: Can't connect to `localhost:ftp'

# install vsftpd:

┌──(kali㉿kali)-[~/Desktop]

└─$ sudo apt install vsftpd

# start vsftpd:

┌──(kali㉿kali)-[~/Desktop]

└─$ service vsftpd start  

# check if it is running:

┌──(kali㉿kali)-[~/Desktop]

└─$ service vsftpd status

**Now any FTP client can FTP to the above host as it has the vsftpd server running.** 

# ftp like..:

┌──(kali㉿kali)-[~/Desktop]

└─$ ftp 172.19.164.14
Connected to 172.19.164.14.
220 (vsFTPd 3.0.3)
Name (172.19.164.14:kali): "the user name of the remote host"
331 Please specify the password.
Password: *password of the remote host"
230 Login successful.
Remote system type is UNIX.
Using binary mode to transfer files.
ftp> 

# ftp help..?

tp> help
Commands may be abbreviated.  Commands are:

1. !               delete          hash            mlsd            pdir            remopts         struct
1. $               dir             help            mlst            pls             rename          sunique
1. account         disconnect      idle            mode            pmlsd           reset           system
1. append          edit            image           modtime         preserve        restart         tenex
1. ascii           epsv            lcd             more            progress        rhelp           throttle
1. bell            epsv4           less            mput            prompt          rmdir           trace
1. binary          epsv6           lpage           mreget          proxy           rstatus         type
1. bye             exit            lpwd            msend           put             runique         umask
1. case            features        ls              newer           pwd             send            unset
1. cd              fget            macdef          nlist           quit            sendport        usage
1. cdup            form            mdelete         nmap            quote           set             user
1. chmod           ftp             mdir            ntrans          rate            site            verbose
1. close           gate            mget            open            rcvbuf          size            xferbuf
1. cr              get             mkdir           page            recv            sndbuf          ?
1. debug           glob            mls             passive         reget           status



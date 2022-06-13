FTP is already installed in a kali as a client, however, per Wikipedia, vsftpd, which is (or very secure FTP daemon),[[1]](https://en.wikipedia.org/wiki/Vsftpd#cite_note-1) is an [FTP](https://en.wikipedia.org/wiki/File_Transfer_Protocol) server for [Unix-like](https://en.wikipedia.org/wiki/Unix-like) systems, including [Linux](https://en.wikipedia.org/wiki/Linux), needs to be installed for external host to FTP to the local host or the remote host need to have the server running for the local host to FTP into. The host initiating the FTP connection doesnt need to have the server running to connect as it's is a client. The File Transfer Protocol (FTP) is a standard [communication protocol](https://en.wikipedia.org/wiki/Communication_protocol) used for the transfer of [computer files](https://en.wikipedia.org/wiki/Computer_file) from a server to a client on a [computer network](https://en.wikipedia.org/wiki/Computer_network). FTP is built on a [client–server model](https://en.wikipedia.org/wiki/Client%E2%80%93server_model) architecture using separate control and data connections between the client and the server.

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


According to Cisco, an interface index value is a unique identifying number for a physical or logical network device. [About Network Interface Index Numbers](https://www.techwalla.com/articles/how-to-find-a-network-interface-index-number)

[INTERFACES](https://tshark.dev/capture/sources/)

**PS C:\Program Files\Wireshark> .\tshark.exe -D**
1. \Device\NPF_{DD927FA5-F14A-462A-A28D-021B818DFEFE} (vEthernet (WSL))
2. \Device\NPF_{917354C8-7436-4EFF-A6B7-E58C1838E99B} (Local Area Connection* 9)
3. \Device\NPF_{9AFC7059-8ABE-4ABE-84B3-CB82A260A88A} (Local Area Connection* 8)
4. \Device\NPF_{DAD45645-7307-4A98-9D27-9DF6E2EA6FCB} (Local Area Connection* 7)
5. \Device\NPF_{0971A0AC-5472-4275-B692-63CB203ADEEC} (Local Area Connection* 1)
6. \Device\NPF_{38DAAF7F-FDE5-43EE-B621-7DC4FDD6B0C0} (Bluetooth Network Connection 2)
7. \Device\NPF_{7E4BEDC8-FFC3-48AA-B37E-C278E1B796A3} (VMware Network Adapter VMnet8)
8. \Device\NPF_{803DB62B-503C-439E-A830-AB4F61D60DF7} (Network Bridge)
9. \Device\NPF_{F25AE2E0-B22E-4A47-ADA1-8FD21B3F19E7} (VMware Network Adapter VMnet1)
10. \Device\NPF_{5DFBDFB8-50AF-4E38-8745-2129E99138E8} (Local Area Connection* 10)
11. \Device\NPF_{86C163EF-20C6-4600-8A58-BC97E3232A76} (VMware Network Adapter VMnet10)
12. \Device\NPF_{2AF5880A-D405-4173-85B3-30ADE1B68739} (VirtualBox Host-Only Network)
13. \Device\NPF_Loopback (Adapter for loopback traffic capture)
14. \Device\NPF_{EE5D9853-FAF1-400B-A061-9082FD4E1E58} (Local Area Connection)
15. \Device\NPF_{9593AD7B-F25A-4238-852B-4652F6101715} (Local Area Connection 2)
16. \\.\USBPcap1 (USBPcap1)
17. \\.\USBPcap2 (USBPcap2)
18. \\.\USBPcap3 (USBPcap3)
19. \\.\USBPcap4 (USBPcap4)


**Exam:1**

**PS C:\Program Files\Wireshark> .\tshark.exe -i 7 -w C:\Users\facea\Desktop\NETWORK-Testing\ws2**

_It is possible for interface number to change if new ones are added or subtracted. Interface name is less likely to change, so prefer it in scripts._

_# Using powershell on Windows_
_Get-NetAdapter | where {$_.Status -eq "Up"} | Select -ExpandProperty Name_
_# BSD & Macos_
_route get default | awk '/interface:/{print $NF}'_
_# Linux_
_route | awk '/^default|^0.0.0.0/{print $NF}'_

**Exam:2**

**PS C:\Program Files\Wireshark> .\tshark.exe -i "VMware Network Adapter VMnet8"**
 
Capturing on 'VMware Network Adapter VMnet8'

       1   0.000000 192.168.72.1 → 239.255.255.250 SSDP 217 54689 1900 239.255.255.250:1900 M-SEARCH * HTTP/1.1

       2   0.019127 192.168.72.1 → 239.255.255.250 SSDP 216 54695 1900 239.255.255.250:1900 M-SEARCH * HTTP/1.1

       3   0.560220 192.168.72.134 → 31.6.70.71   TLSv1.2 590 40126 9001  Application Data
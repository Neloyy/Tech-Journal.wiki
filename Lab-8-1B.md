ping from computers:

<img width="669" height="125" alt="{22A4E4B9-8453-4392-A45B-DFD0A1FA67EF}" src="https://github.com/user-attachments/assets/e1170210-74ff-49ff-8dec-158180026e40" />


West Router:

<img width="662" height="347" alt="{03AEBD9B-3FFB-4AB0-ABB5-D3B0C20FE308}" src="https://github.com/user-attachments/assets/289128a2-5693-44be-b346-4bdb97d58e55" />

Data Center:

<img width="706" height="337" alt="{5318DD87-2D8F-4692-B45E-030DACA30A7F}" src="https://github.com/user-attachments/assets/bd584ce3-6ba3-4782-af24-51d428714409" />

East Router:

<img width="669" height="309" alt="{8EFF80AE-C7F8-4DDD-8722-E46D6FEEBBBB}" src="https://github.com/user-attachments/assets/d31c1ffa-27d5-45a7-9ca0-8d87b628fcc8" />


Commands used 
```
enable
configure terminal
hostname Jake-DataCenterRouter3
no ip domain-lookup
interface g0/2
 ip address 10.2.1.2 255.255.255.248
 no shutdown
 exit
interface g0/0
 ip address 10.2.1.22 255.255.255.252
 no shutdown
 exit
interface g0/1
 ip address 10.2.1.33 255.255.255.252
 no shutdown
 exit
router ospf 1
 network 10.2.1.0 0.0.0.7 area 0
 network 10.2.1.20 0.0.0.3 area 0
 network 10.2.1.32 0.0.0.3 area 0
 end
copy running-config startup-config
```

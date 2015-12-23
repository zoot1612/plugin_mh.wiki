http://www.electrodragon.com/w/WI05_Wifi_Module

AT commands list

    enqiry format example, AT+WMODE
    Set format example, AT+WMODE=AP
    Commands end up with <CR> carriage return.
    Can use secureCRT serial tool, default settings as the picture shown below

Wi05 secureCRT default.png
Commands 	Description 	Parameter 	Examples(Enquiry/Set) 	Category
E 	turn on/off return message info 	- 	AT+E 	administration
WMODE 	Check module working mode (AP/STA/AP+STA) 	AP, STA, AP+STA 	AT+WMODE; AT+WMODE=AP 	administration
ENTM 	enter into data communication mode 	- 	AT+ENTM 	administration
TMODE 	set/check data mode 	throughput: uart data communication, cmd: commands mode, pwm: GPIO mode 	AT+TMODE 	administration
MID 	Check module ID 	- 	AT+MID 	administration
RELD 	return to factory mode 	- 	AT+RELD 	administration
Z 	Restart module 	- 	AT+Z 	administration
H 	Help command 	- 	AT+H 	administration
CFTGF 	copy user configuration to factory configuration 	- 	AT+CFTGF 	administration
UART 	Check UART settings 	AT+UART=baud rate (115200), data bit(8), stop bit (1 or 2), parity (None, even, odd), flow control(NFC, FC) 	AT+UART; AT+UART=1200,8,1,NONE,NFC 	UART
Ping 	network command ping 	AT+ping=IP address 	AT+PING 	PING
SEND 	Send TCP data 	AT+send=(data length), enter data to send within 3 seconds after commands 	AT+send=10 	Socket A
RECV 	receive TCP data 	AT+recv=(data length), enter data to receive within 3 seconds after commands 	AT+recv=10 	Socket A
NETP 	check/set socket protocol 	TCP, UPD 	AT+NETP; AT+NETP=UPD, Client, 9090, 10.10.254.22 	Socket A
MAXSK 	maximum TCP client connected number 	1~5 	AT+MAXSK; AT+MAXSK=10 	socket A
TCPLK 	check if TCP connection is made 	on/off 	AT+TCPLK 	Socket A
TCPTO 	check/set TCP time out 	unit is seconds 	AT+TCPTO; AT+TCPTO=400 	Socket A
TCPDIS 	set on/off TCP connection 	on/off 	AT+TCPDIS; AT+TCPDIS=on 	Socket A
SNDB 	Send TCP data via TCP-B 	AT+send=(data length), enter data to send within 3 seconds 	AT+SNDB; AT+SNDB=10 	Socket B
RCVB 	receive TCP data via TCP-B 	AT+recv=(data length), enter data to receive within 3 seconds 	AT+RCVB; AT+RCVB=10 	Socket B
SOCKB 	check/set socket protocol via TCP-B 	TCP, UPD 	AT+SOCKB; AT+SOCKB=TCP, 9090, 10.10.254.22 	Socket B
TCPLKB 	check if TCP connection is made via TCP-B 	on/off 	AT+TCPLKB 	Socket B
TCPTOB 	check/set TCP time out via TCP-B 	- 	AT+TCPTOB; AT+TCPTOB=400 	Socket B
TCPDISB 	set on/off TCP connection via TCP-B 	on/off 	AT+TCPDISB; AT+ TCPDISB=on 	Socket B
WSSSID 	Check/set associated access point ID SSID 		AT+WSSSID; AT+WSSSID=Electrodragon 	STA Commands
WSKEY 	Check/set encryption parameters 	AT+WSKEY=auth(open, shared, WPAPSK, WPA2PSK),encryp(None, WEP-H, WEP-A, TKIP, AES), key 	AT+WSKEY; AT+WSKEY=WPA2PSK, TKIP, Electrodragon 	STA Commands
WANN 	Check/set STA parameters 	AT+WANN=mode(static,DHCP), address, mask, gateway 	AT+WANN; - 	STA Commands
WSMAC 	Check/set MAC parameters 	AT+WSMAC=8888 (default value), mac address 	AT+WSMAC; AT+WSMAC=8888, D8B0CFFF1234 	STA Commands
WSLK 	Check/set wireless link status 		AT+WSLK 	STA Commands
WSCAN 	search AP 		AT+WSCAN 	STA Commands
WSDNS 	Check/set DNS address in STA mode 		AT+WSDNS; AT+WSDNS=10.10.100.254 	STA Commands
LANN 	Check/set AP parameters 	AT+LANN=ipaddress, mask 	- 	AP Commands
WAP 	Check/set wifi parameters 	AT+WAP=wifi mode (11BGN, 11B, 11BG), ssid, channel (only 1 now) 	AT+WAP; AT+WAP=11BGN, Electrodrgon, 1 	AP Commands
WAKEY 	Check/set encryption parameters 	AT+WAKEY=auth(open, WPA2PSK),encryp(None, AES), key 	AT+WAKEY; AT+WAKEY=WPA2PSK, AES, ELectrdragon 	AP Commands
WAMAC 	Check/set MAC parameters 	(DO not use this, please contact us to set otherwise it will cause problems) 	AP Commands
WADHCP 	Check/set DHCP server status 	on/off 	AT+WADHCP; AT+WADHCP=on 	AP Commands
WALK 	Check MAC address of connected STAs 	- 	AT+WALK 	AP Commands
WALKIND 	Check/set connection status 	- 	AT+WALKIND; AT+WALKIND=on 	AP Commands
NTPRF 	check/set time correction interval 	0~720, unit in minutes 	AT+NTPRF; AT+NTPRF=5 	Others
NTPEN 	turn on/oof tiem correction 	- 	AT+NTPEN; AT+NTPEN=on 	Others
NTPTM 	check time 	- 	AT+NTPTM 	Others
WRMID 	Set module ID 	- 	AT+WRMID=Eletrodragon 	Others
MDCH 	set module wifi auto switch function; on, off, auto, or time interval from 3-120 fro moduel to restart when it has error 	- 	AT+MDCH; AT+MDCH=Auto 	Others
TXPWR 	set module power level 	0-24, each value equa to -0.5dbm, so 1 equa to -0.5dbm, default 0 is 24 dbm 	AT+TXPWR; AT+TXPWR=5 	Others
WPS 	turn on module WPS function 	- 	AT+WPS 	Others
SMTLK 	turn on module smart link function 	- 	AT+SMTLK 	Others
LPTIO 	turn on/off ready, link indication function 	on: ready, link, wps functions mapped to pins 	AT+LPTIO; AT+LPTIO=on 	Others
GPIO/PWM mode
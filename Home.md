Setup Netcat Listener - the one that we will connect to

nc -nlvp 4444  

Setup Netcat Client - the one that is connecting to the listener

nc -nv 10.10.10.22 4444

Transfer Files through Netcat

[windows]
nc -nlvp 4444 > incoming.exe

[linux]
locate wget.exe

nc -nv 10.0.0.22 4444 < /usr/share/windows-binaries/wget.exe
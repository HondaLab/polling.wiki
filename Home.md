Welcome to the polling wiki!

Read ["Readme"](https://github.com/HondaLab/polling/blob/master/README.md) as an introduction and abstract of a polling.

[Noblocking UDP socket communication link](https://github.com/HondaLab/Robot-Intelligence/wiki/Python%E3%81%A7socket%E9%80%9A%E4%BF%A1%E3%81%99%E3%82%8B) has detail description to realize a real-time communication of data.

An example to realize socket communication between programs is shown in followin figure.

![corabo2](https://github.com/HondaLab/polling/blob/master/Socket.png)

We use three files of the Python code, socket[xx].py, send_[yy].py and recv_[zz].py.
[xx] describes versin number of the common code in which IP address (ADDR), PORT and UDP class are defined.
Both [yy] and [zz] mean also version of these programs for example 'exasample'.
These version number (or name) should be changed for new version to making code for your pourpose.  

'ADDR' is a IP address or host name defined in /etc/host.
This ADDR should be address for a machine of receiveing socket data.
In this example, that should be IP address of 'Debian PC'

Of cource, you are able to send data from 'Debian PC to 'robot'.
In that case, UDP_Send class is used in 'Debian PC' and UDP_Recv class in 'robot'. 

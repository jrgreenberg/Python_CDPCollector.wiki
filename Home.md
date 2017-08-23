``Welcome to the Python_CDPCollector wiki!

#Purpose:<BR>
Python Script that reads in a list of IPs (routers/switches) and outputs a file that shows if a specific CDP string is matched. The purpose is to quickly find all devices (phones/APs/etc) that match the given criteria in a given network

#Language<BR>
Python

#Required Libraries<BR>
  sys<BR>
  time<BR>
  csv<BR>
  socket<BR>
  telnetlib<BR>
  paramiko<BR>
  
#Definitions:<BR>
  ifile = .csv file to read in (IPs). Note that you could add additional columns such as username and password for each specific connection<BR>
  ofile = output doucment name<BR>
  uname = device username<BR>
  password = device password<BR>
  CDP Search String..
    `for line in output1:`<BR>
         `if "MS" in line:`<BR>
                    change the "MS" to the your search string (ie ATA, WS-2960X, IPPHONE, etc)

Copy the log file (LOG00XXX.TXT) to the LogParser folder

Execute BlackboxCC3D.py (you may get errors mostly because missing some python3 libraries)

The TXT will be parsed to csv file and a pyplot window will automatically open:

![Flight Record](https://github.com/gongtao0607/BlackboxCC3D/raw/master/Docs/Flight%20Record.PNG)

The BlackboxCC3D.py finds the latest LOGXXXXX.TXT in current directry. You can override by provide the file name as a parameter
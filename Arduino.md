
### Arduino integration

If we want the pi to comunicate with the arduino we will need two additional libraries: ASYNC and StreamDevice. With this two piece of software we will be able to setup a serial comunication between the epics ioc on the pi and the arduino. This is usefull if you need to run a real time program on a more stable system; The pi will handle the IOC and will send the arduino the parameter, while the arduino will execute the program.

Let-s install the libraries. Enter in the ``~/Downloads`` folder and the download the files with this two command:

```shell
wget http://aps.anl.gov/epics/download/modules/asyn4-28.tar.gz
wget http://epics.web.psi.ch/software/streamdevice/StreamDevice-2.tgz
```
After that go in your EPICS base (``~/base-3.14.12.7``) folder and create a new folder called  ``modules``:

```
cd ~/base
mkdir modules
```
The first library that we will install is ASYNC, because it-s required for StreamDevice. Extract the library and create a soft link to the folder with this two command:

```shell
tar -zxf ~/Downloads/asyn4-28.tar.gz -C ~/base-3.14.12.7/modules/
ln -s /home/pi/base-3.14.12.7/modules/asyn4-28 /home/pi/base-3.14.12.7/modules/asyn
```

After that enter the async folder with ``cd ~/base-3.14.12.7/modules/async`` and edit the ``RELEASE`` file located in the ``configure`` folder using ``nano`` as always.
-Comment out the IPAC line
-Comment out the SNCSEQ line
-Comment out the EPICS_BASE line and add the following line ``EPICS_BASE=/home/pi/base-3.14.12.7``
After that in ``~/base-3.14.12.7/modules/async`` run ``make``.

When this completes, the system is ready for installation of the Stream Device library. Create a new folder inside the modules and then extract there the libraray that we downloaded. after that run the ``makeBaseApp.pl`` script, with these commands:

```shell
mkdir /home/pi/base-3.14.12.7/modules/stream
cd /home/pi/base-3.14.12.7/modules/stream
tar -zxvf ~/Downloads/StreamDevice-2.tgz -C  /home/pi/base-3.14.12.7/modules/stream
makeBaseApp.pl -t support
```

The last command will ask you the application name; just press ``Enter`` to continue.

In order to let StreamDevice knows where ASYNC is, add the following line of code in the ``RELEASE`` file located in the configure folder:

```shell
ASYN=/home/pi/base-3.14.12.7/modules/asyn
```

To finish the installation run ``make`` in ``~/base-3.14.12.7/modules/stream``. Once this completes, ``cd`` into ``StreamDevice-2-6``, and run ``make`` again.

### Serial communication between Pi and Arduino
The first thing to do is to tell our epics application ehere are the two libraries that we just installed. To do so, edit the ``RELEASE`` file located in ``~/my_app/configure/`` and add the following lines of code:

```
ASYN=/home/pi/base-3.14.12.7/modules/asyn
STREAM=/home/pi/base-3.14.12.7/modules/stream
```

After that we need to create a ``my_protocol.proto`` file that will contain the instruction for epics on what to send to the arduino via serial comunication. Create this file using ``nano`` in the Db folder of your application (``~/my_app/my_appApp/Db/``):

```
Terminator = LF;
set_parameter {
    out "P%d\n";
    ExtraInput = Ignore;
}

get_value {
    out "R";
    in "R %s";
    ExtraInput = Ignore;
}
```
The first line tells EPICS how to terminate strings, and this matches the expectations of the Arduino Serial code. The function ``set_parameter`` tells epics to write something (in our case the letter "P" followed by an integer and a new line) in the serial bus, while the ``get_value`` tells epics to expect something (in our case the letter "R" followed by a string) from the serial bus. We will use this information later, in the arduino code. 

Now we need a new database record that will store the parameter that we want to send to the arduino. Open ``my_database.db`` using Visual DCT and create a new analog output (ao) record called ``my_param``. Double click on it to open the properties and edit the DTYP to "stream" and the OUT to ``@my_protocol.proto set_parameter() $(PORT)``. Everytime this record gets processed, the ``set_parameter()`` function defined in the proto file will be executed, with its output oing in the seial port indicated (in this case ``$(PORT)``, we will set the right port in the next step).

Create a second analog input record called ``my_value``. Double click on it to open the properties and edit the DTYP to "stream" and the INP to ``@my_protocol.proto get_value() $(PORT)``

Now we need to modify the Makefile. Move to ``~/my_app/my_appApp/src`` and edit the Makefile you find in there using ``nano``. After the line that says, ``myapp_DBD += base.dbd``, add the following lines:

```
my_app_DBD += asyn.dbd
my_app_DBD += stream.dbd
my_app_DBD += drvAsynIPPort.dbd
my_app_DBD += drvAsynSerialPort.dbd
```
and near the end of the file, after the line ``#  ADD EXTRA GNUMAKE RULES BELOW HERE`` add:

```
my_app_LIBS += asyn
my_app_LIBS += stream
```

Now move to ``~/my_app/iocBoot/iocmy_app`` and edit the ``st.cmd`` file. After ``> envPaths`` (near the top), add the following

```
epicsEnvSet(STREAM_PROTOCOL_PATH,"../../my_appApp/Db")
```

After the line, ” my_app_registerRecordDeviceDriver pdbbase”, add the following


```
drvAsynSerialPortConfigure("SERIALPORT","/dev/ttyACM0",0,0,0)
asynSetOption("SERIALPORT",-1,"baud","115200")
asynSetOption("SERIALPORT",-1,"bits","8")
asynSetOption("SERIALPORT",-1,"parity","none")
asynSetOption("SERIALPORT",-1,"stop","1")
asynSetOption("SERIALPORT",-1,"clocal","Y")
asynSetOption("SERIALPORT",-1,"crtscts","N")
dbLoadRecords("db/my_database.db","PORT='SERIALPORT'")
```

These lines configure a serial connection called “SERIALPORT”, linked to /dev/ttyACM0 (the arduino should be connected to this port, but check if it's true), and then set all the options so that the serial communications works in the way that the Arduino expects. Now that this connection has been defined, it can be used in place of the $(PORT) variable referred to in the database definition file.

In this same file (``st.cmd``), change any references to $(TOP) to ``/home/pi/my_app``, and any references to $(IOC) to ``iocmy_app``.

Finally go to ``~/my_app`` and ``make``.

Now we need to write the code that will go inside the arduino. The following code is an example:

```c
String input = "";
int parameter;

void setup() {
 Serial.begin(115200); 
 }
 
void loop () {

 while (Serial.available()>0){
   char lastRecvd = Serial.read();
   if (lastRecvd == '\n') { 
     switch (input[0]) {
       case 'P': // A write command has come in
         input = input.substring(1,input.length());
         parameter=input.toInt();
         input = "";
         break;
       case 'R': // A read command has come in
         Serial.print("something"); 
         input = "";
         break;
       default:
         break;
     }
   }
   else { // Input is still coming in
     input += lastRecvd;
   }
 }
}
 
```
In the ``setup()`` we setup the serial comunication. In the ``loop()`` the arduino scans the serial and record when something comes through. If it gets the letter "P" he will set the variable ``parameter`` to what it received from the serial. If it receives a "R" it will write something to the serial bus. 

This code, together with the proto file, connects the two records that we created to the serial, allowing the arduino to read and write them. 

### Arduino + Pi 16 channel multiplexer controller
In this github repository you can find all the file necessary to create an EPICS application that can comunicate to an arduino in order to control a minicircuits [USB / TTL RF SP16T Switch](https://www.minicircuits.com/pdfs/USB-1SP16T-83H.pdf), a 16 channel multiplexer in two different modes:
- Manual mode: you can set the channel that you want to output
- Automatic mode: you can select one or more channels and the arduino will continuously switch between them, after it detects a trigger signal. you can set how long a channel is selected as output (dwell time), how many times you want to switch between the selected channels (cycles), and the delay from the trigger signal.

The file provided are:
- the ``.proto`` [file](https://github.com/lorenzo-campana/bpm/blob/master/serial_communication.proto) for the serial comunication 
- the [sketch](https://github.com/lorenzo-campana/bpm/blob/master/bpm_switch.ino) for the arduino

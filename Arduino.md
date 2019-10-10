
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


It reads all the test scripts from the XML file. Pretty self-explanatory. 
* "delay" is in ms
* "repeat" loops that number of iterations at that level. If in the "messages" element like below, it will loop all repeat all messages in order. If in the individual message, it repeats that message, then moves to the next.
* "active" flags if that integration / message set / message is loaded and run. 

e.g. \<Messages name="Nurse Call Load-Test" type="TAPMessage" delay="0" repeat="30" active="true"\>


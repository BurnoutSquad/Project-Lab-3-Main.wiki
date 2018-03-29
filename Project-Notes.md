3/22/18 
David has servo arm working in a general sense. Just need to configure it for the project task and add electromagnet. Jeremiah has video interfacing working. I have set up a breadboard with the MSP430 chip on it for on board programming until we get our PCB. We are able to control Johnny 5 through laptop, video and board interface. Video is just used for sight right now but blob detection is next step. Once we have blob detection we will be able to control navigation based off video image. 

3/15/18 
Changed navigation sensors from ultrasonic to analog IR distance sensors. IR distance sensors are more suitable for the task and don't require as many dedicated pins on MSP430 (1 each rather than 2 each for ultrasonic sensors).

3/27/18
Redesigned and updated Eagle Cad Schematic and Bread Board. Changed trace wire width to 30 mil and ground plane width to 812. Added two 3pin headers for 2 leftover pins on MSP430. Both pinouts are GND, 5V In, and Output. Sent Gerber files to Advanced Circuits to have them check for any missed errors. Got feedback that only errors were 5 Solder Mask Clearance Errors. All 5 are from the .01uF Capacitors. I need to get further guidance on either how to fix this or if it can be ignored. The package is from Sparkfun so I can't edit it. And from all my research you can only change SMD from library package. I have created a parts list and everything is ready to be ordered once I get final advice on SMD's.   
 

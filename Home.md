Welcome to the homework-1 wiki!
1. Using Raspberry Pi to control the LED.
2. a Raspberry Pi motherboard, a T-cobbler, a LED light, a 40 pin GPIO header, a resistance, breadboard, two 1-pin cables, console cable. Software: Mac OX X and Raspbian software. Raspbian has already installed in the SD card. SD card image writer download from (http://www.tweaking4all.com/software/macosx-software/macosx-apple-pi-baker/)
3. a. Plug in T-cobbler with breadboard(40-pin GPIO header has already bonded with T-cobbler)
   b. Link Raspberry Pi motherboard with 40-pin GPIO header
   c. Connect 1-pin cable in GPIO 17 (pin-11) to the positive, Plug the negative of the LED into the positive of resistance.Last, plug the negative of resistance into GND(pin-14)
   d. Use console cable (black pin goes to GND, green pin goes to RXD) Then, connect to MAC.
   e. Plug SD into slot. Then, starting up.
   f. Insert username and password.
   e. use build-in GPIO
   1. get the access of the root of system.
   2. insert 'sudo python'. Then insert 'import PRI.GPIO ad the GPIO'
   3. setup pin number. insert 'GPIO.setmode(GPIO.BCM)'.Then turn on the pin and insert 'GPIO.setup(11, GPIO.OUT)
   4. if you want to turn on the LED(insert 'GPIO.output(11, GPIO.HIGH)'
      if u want to turn off the LED(insert 'GPIO.output(11, GPIO.LOW)'
   5. Exit the python command
4. There are three steps you need to be careful during the installment.
  1. GPIO
  2. software use
  3. terminal use

5. How to make two LED in parallel?
   answer: Separately connect two 1-pin cable with GPIO 17(pin-11) and GPIO 27(pin-13). Connect another side of the two 1-pin cable to the positive of resistance. Connect the negative side of resistance to the positive side of LED. Connect the negative side of LED with one 2-pin cable. Connect the another side(1-pin) to GND (pin-14)
 



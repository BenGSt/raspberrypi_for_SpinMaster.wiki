
#   GPIO system files  

    # Create a GPIO file access:
    echo 11 > /sys/class/gpio/export
 
    # Configure the Pin Direction (In/Out):
    echo out > /sys/class/gpio/gpio11/direction

    # Write a value to GPIO11:
    echo 1 > /sys/class/gpio/gpio11/value
    echo 0 > /sys/class/gpio/gpio11/value

    # Delete the created GPIO (11)
    echo 11 > /sys/class/gpio/unexport

see https://sites.google.com/site/semilleroadt/raspberry-pi-tutorials/gpio

# PWM 

There are 3 ways to generate PWM: Fully hardware PWM, DMA timed PWM, Software Timed PWM.

Read more here: https://raspberrypi.stackexchange.com/questions/100641/whats-the-difference-between-soft-pwm-and-pwm

  Hardware PWM (2 channels availabe, on 2 pins each, chan 0: 18/12, chan 1: 19/13): 
    
    # enable pwm 
    echo dtoverlay=pwm,pin=18,func=2 >> /boot/config.txt
    reboot 

    # another version
    dtoverlay=pwm-2chan-with-clk
    # Without arguments, GPIO_18 is the default pin for PWM0 and GPIO_19 is the default for PWM1.

    # Suppose you wanted to use GPIO_12 for PWM0 and GPIO_13 for PWM1, then you could provide arguments to the overlay like this
    dtoverlay=pwm-2chan,pin=12,func=4,pin2=13,func2=4


    
    # Prior to using a channel you must export it first.
    echo 0 > /sys/class/pwm/pwmchip0/export 

    # Here is a 100 Hz pulse with an 80% duty cycle.
    echo 10000000 > /sys/class/pwm/pwmchip0/pwm0/period
    echo 8000000 > /sys/class/pwm/pwmchip0/pwm0/duty_cycle
    echo 1 > /sys/class/pwm/pwmchip0/pwm0/enable

    #PWM sysfs interface can be found in the Linux documentation: https://www.kernel.org/doc/Documentation/pwm.txt
    https://jumpnowtek.com/rpi/Using-the-Raspberry-Pi-Hardware-PWM-timers.html
  

  DMA PWM (?channels available, on  pins ?):
    # how it works: 
    https://iosoft.blog/2020/05/25/raspberry-pi-dma-programming/

    We will use the RPIO software bundle for dma pwm in this project. 
    https://pythonhosted.org/RPIO/
    
    sudo python3 -m pip install RPIO










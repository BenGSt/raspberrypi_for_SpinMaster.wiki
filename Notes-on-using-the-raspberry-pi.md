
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

Hardware PWM: 
https://jumpnowtek.com/rpi/Using-the-Raspberry-Pi-Hardware-PWM-timers.html
# list available kernal modules
find /lib/modules/$(uname -r) -type f -name '*.ko*'

# list loaded modules
lsmod

# load pwm module
 modprobe pwm-bcm2835
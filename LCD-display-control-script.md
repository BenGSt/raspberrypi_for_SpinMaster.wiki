Hi Yoav, I took the liberty of explaining how I think this page should look, please contact me with any comments, or write them here. Thanks.

 # Usage:
 python script_name.py <required args> [options]

Available Options: 

   -

   -

   -

Dependencies: // @Yoav: Ok

   - ./lcd_spinmaster/drivers/

Location:  ./lcd_spinmaster/


Tests:

    -




 # Additional development required:
1. timer feature - e.g. lcd_ctrl --print "Hello SpinMaster" --time 30s // @Yoav: ok
2. clear screen : lcd_ctrl --wipe                                      // @Yoav: ok
3. control each line in the screen separately: lcd_ctrl --line 1 --wipe --line 2 --print "Running Test: a.test" --time 10s // 

@Yoav: Good idea, maybe also add a full screen option? --full_screen ?

@Ben: Sure if you want to.

4. scrolling text: lcd_ctrl --line 2 --print "long text ssssssssssssssssssssssssssssssssssss" --scroll // 

// @Yoav: scrolling horizontally?

@Ben: Yes.

@yoav: 5. print from file lcd_ctrl --full_screen --print --file ".\address"

@Ben: Nice! change ".\address" to \<path\>:    print from file lcd_ctrl --full_screen --print --file \<path\>


The above features are implemented as python functions the examples in ./lcd_spinmaster/lcd/ // @Yoav: ok

5. I suggest you  rename the script to lcd_ctrl and make it executable in the shell as ./lcd_ctrl <options> (not python lcd_ctrl).  // @Yoav: done


If you forget to close the RDT somewhere and you need to kill it and start it locally, try

    % sudo service xrdp restart

This will restart Everybody!

login through an ssh command and kill Xvnc if you forget to close elsewhere.

     ps aux | grep Wandell | grep Xvnc

Then you kill your Xvnc process and leave others alone.

Or 

     killall -u wandell



Typically, use Microsoft Remote Desktop with these parameters

```
No gateway configured
Resolution: Native
Colors:  True COlor (24 bit)
Full screen mode: OS X native
I don't start in full screen mode.  But I do make it full screen after a while.
```

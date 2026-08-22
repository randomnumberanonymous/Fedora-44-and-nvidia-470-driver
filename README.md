
I have a core i5 10400 system on 410 or 420 motherboard and gt 740 card. I have a Zr30w monitor that needs either display port or dvid to display 2560x1600. So I had to use the gt 740 as the motherboard only had vga, also the cpu was heating as my environment has ambient temprature in 35 deg C and higher. So I had to use the output from gt740 or buy a new card.

When I upgraded to Fedora 44, the nouveu driver was malfunctioning and my cpu was running hot like in 70s. I thought probably the noveau driver was not able work with xwayland and the  Kepler model card. So I had to use a X window system. So the only default option was i3 spin. So I installed Fedora 44 i3 spin.

But the nouveau driver + x11 + i3 session was crashing arbitrarily. So as a last resort I tried installing the legacy nvidia 470 driver on my system.

This is a documentation of the process. 

I benefitted from the knowledge shared by others. So I thought I should also document and share. This may be useful to someone.

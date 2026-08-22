
I have a core i5 10400 system on 410 or 420 motherboard and GT 740 card. I have a Zr30w monitor that needs either display port or DVI-d to display 2560x1600. So I had to use the GT 740 as the motherboard only had vga, also the cpu was running hot as my environment has ambient temprature in 35 deg C and higher range. So I had to use the output from GT 740 or buy a new card. In this economy I wanted to avoid it. 

When I upgraded to Fedora 44, the nouveu driver was malfunctioning and my cpu was running hot like in 70s. I thought probably the nouveau driver was not able work with wayland and the Kepler model card. So I had to use Xorg. So the only default option was i3 spin as I didnot want to leave Fedora. So I installed Fedora 44 i3 spin.

But the nouveau driver + Xorg + i3 session was crashing arbitrarily. I tried t live with it for a month. But it was reducing my quality of life. So as a last resort I tried installing the legacy nvidia 470 driver on my system. It was a last resort because my previous attempts to install nvidia drivers from scratch had required a complete reinstall of my system. 

This is a documentation of the process. 

I benefitted from the knowledge that was shared by others. So I thought I should also document and share. This may be useful to someone.

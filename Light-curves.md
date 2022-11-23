# 3D light curves

**plotartislightcurve** will plot bolometric light curves read from the light_curve_res.out files.

All angles can be plotted using **-plotviewingangle -1** or angles can be chosen with e.g. **-plotviewingangle 0 10 50**

To colour each viewing angle by cos(theta) use **--colorbarcostheta** or by phi use **--colorbarphi**

**plotartislightcurve -plotviewingangle -1 --colorbarcostheta** makes the following plot:
![plotlightcurve](https://user-images.githubusercontent.com/15955065/203544134-3b17a226-c2f1-4618-a288-68c434c7a186.jpg)

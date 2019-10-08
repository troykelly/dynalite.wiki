Philips Dynalite can integrate incredibly well with almost any system that can sit on the same network and send events.
## Elk M1 / Ness M1 Panel
The Elk/Ness M1 Panel is an exceptionally old, no longer maintained, security/automation panel.
Although Elk and Ness have given up on it - the panel has a fairly large install base and an active community of home automation enthusiasts who use it.
Using an [M1XSP](https://www.elkproducts.com/product-catalog/elk-m1xsp-lighting-and-thermostat-interface-serial-port-expander) to bridge between the two proprietary networks, you can enhance a lot of functionality on both sides.
* Use M1 PIR's to trigger lighting/presence events in areas
* Use Dyanlite panels to trigger M1 tasks (arm areas, open gates, etc)
PLC / Controller Code Example - ([Full Example Here](https://github.com/troykelly/dynalite/blob/master/templates/integration/elkm1/ElkM1_MotionLighting.evt))
By using Area 255 as a functional event area and sending PIR tripped messages from the M1 you can trigger lighting events.
```
	start(0x1c,ManagedArea,x,x,x,x,x)		//task is triggered on managed area changes
```

## Home Assistant (Hassio)
Home Assistant does not have a native library, but there is one available [here](https://github.com/troykelly/hassio-component-dynalite).
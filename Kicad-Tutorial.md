## Libraries
https://www.researchgate.net/post/How_can_I_import_libraries_in_KiCad

```
drasko@Lenin:~$ ls /usr/local/share/kicad/library/
74xgxx.dcm   adc-dac.lib          cmos4000.dcm            cypress.dcm        display.lib      graphic.dcm    linear.dcm              microchip_pic12mcu.dcm  microcontrollers.lib  nxp_armmcu.dcm  powerint.dcm    relays.dcm    special.dcm   switches.lib     valves.dcm
74xgxx.lib   analog_switches.dcm  cmos4000.lib            cypress.lib        dsp.dcm          graphic.lib    linear.lib              microchip_pic12mcu.lib  motor_drivers.dcm     nxp_armmcu.lib  powerint.lib    relays.lib    special.lib   texas.dcm        valves.lib
74xx.dcm     analog_switches.lib  cmos_ieee.dcm           dc-dc.dcm          dsp.lib          hc11.lib       logo.lib                microchip_pic16mcu.dcm  motor_drivers.lib     onsemi.dcm      power.lib       rfcom.dcm     stm32.dcm     texas.lib        video.dcm
74xx.lib     atmel.dcm            cmos_ieee.lib           dc-dc.lib          elec-unifil.dcm  intel.dcm      memory.dcm              microchip_pic16mcu.lib  motorola.dcm          onsemi.lib      pspice.dcm      rfcom.lib     stm32.lib     transf.dcm       video.lib
ac-dc.dcm    atmel.lib            conn.dcm                device.dcm         elec-unifil.lib  intel.lib      memory.lib              microchip_pic18mcu.dcm  motorola.lib          opto.dcm        pspice.lib      sensors.dcm   stm8.dcm      transf.lib       xilinx.dcm
ac-dc.lib    audio.dcm            conn.lib                device.lib         ftdi.dcm         interface.dcm  microchip.dcm           microchip_pic18mcu.lib  msp430.dcm            opto.lib        references.dcm  sensors.lib   stm8.lib      transistors.dcm  xilinx.lib
actel.dcm    audio.lib            contrib.dcm             digital-audio.dcm  ftdi.lib         interface.lib  microchip.lib           microchip_pic32mcu.dcm  msp430.lib            philips.dcm     references.lib  silabs.dcm    supertex.dcm  transistors.lib
actel.lib    brooktre.dcm         contrib.lib             digital-audio.lib  gennum.dcm       ir.dcm         microchip_pic10mcu.dcm  microchip_pic32mcu.lib  nordicsemi.dcm        philips.lib     regul.dcm       silabs.lib    supertex.lib  ttl_ieee.dcm
adc-dac.dcm  brooktre.lib         contrib_symbols_dl1eic  display.dcm        gennum.lib       ir.lib         microchip_pic10mcu.lib  microcontrollers.dcm    nordicsemi.lib        power.dcm       regul.lib       siliconi.lib  switches.dcm  ttl_ieee.lib
drasko@Lenin:~$
```

### Install ESP12 Lib
```
drasko@Lenin:~/kicad/lib$ git clone https://github.com/jdunmire/kicad-ESP8266.git
```

In KiCAD:
```
Preferences -> Component Libraries
```
Then add `ESP8266.lib` to `Component library files` (top window), and ALSO add `kicad-ESP8266` folder to `User defined search path` - middle wondow
# BATMON

### A Pi &amp; Python DC Volt &amp; Current Monitor

**Batmon** is a Raspberry Pi Zero W running my own Python code using an INA226 voltage & current module, a relay and a tiny OLED display. This particular INA226 module is good for DC circuits up to 36 volts and up to 20 amps of current.

This tool does a few things for me that I find simply delightful.
- It monitors the voltage of a DC power source up to 36 volts.
- It monitors the current draw of an associated circuit up to 20 amps.
- It shares these statistics with my MQTT servers (brokers).
- It logs readings every second or so.
- A middle-button press stops logging and then emails me a .csv file of the last log.
- A long-press clears all the old logs out of the log folder.
- A left-button press inserts a flag into the log indicating a new test of some kind.
- Pressing the red button shuts the Pi down gracefully.
- Various different test leads can be used by means of the XT60 connectors.
- A relay provides a way to signal a change in current level. I use a continuity checker attached there.

A full description and parts list can be found on my blog, [drgerg.com](https://www.drgerg.com/batmon.html). 

![BATMON the Kit](./OpenSCAD/10-the-kit.jpg)

(Not for sale as a kit. Build your own.)

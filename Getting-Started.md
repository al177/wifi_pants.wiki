Just bought WiFi Pants for your Raspberry Pi?  Here's what you need to get it going.

# Planning
- or -
A Moment Before Your Iron Heats Up

You now have in your possession the world's first clothing-themed Raspberry Pi Zero WiFi and power supply add-on.  Please take this time to consider how to use it wisely.

## Power options

The WiFi Pants board's power supply is designed to run the Pi, attached HATs, and USB devices from a battery.  The converter supplies up to 10 watts to the Pi at 5V, and is 85-95% efficient depending on the battery voltage.  There is a low voltage cutoff that shuts the Pi down if the battery voltage drops below 2.7V to prevent over discharge of batteries.

The battery or other power source should be able to provide enough power to boost up to 5V.  If you're new to this, you should pick a battery that lets the power supply run at its full 10W range (5V at 2A), which I'll go into detail on below.  But if you know your project won't draw anywhere near 2A from the 5V supply, then you can use an 85% worst-case efficiency and your estimated current draw to figure out how much current your battery will need to feed.

### Lithium Ion and LiPo

LiPo and LiIon batteries work great with the WiFi Pants.  When choosing a Lithium battery, look for a 1S (3.7V) battery that can supply at least 3A continuously.  In lithium battery language, and most RC model shops, this is the "C" discharge rating of the battery, which is multiplied by the pack's capacity in mAh to give the maximum current the battery can crank out.  A battery that's sold as "2200mAh 1S 2C" can provide 4400mAh or 4.4A at 3.7V.

Lithium rechargeable batteries have some safety concerns that other battery types don't.  They are very good at catching fire, especially if they overheat during charging or discharging.  They also become more likely to short themselves out and overheat if they are charged at too high a voltage or allowed to discharge below a certain voltage.

WiFi Pants has an undervoltage lock-out of 2.7V which should keep most batteries safe from being under-discharged.  However WiFi Pants does not handle charging the battery and does not have an overvoltage cutoff.

For safety reasons, follow these recommendations when using a lithium battery:

* Choose a battery that can provide 3 amps at 3.7V continuously safely
* Use a battery with built-in under and overvoltage protection.  These are often called "protected cells", "PCM", or "PCB".
* Make sure the battery wires are secured with a properly crimped connector or solder connection
* Use strain reliefs where possible to prevent battery wires from being yanked off the board
* Tape over exposed battery connections, specifically the battery + connections on the bottom of the Pants board after the connector is soldered
* Don't put the battery in a place where it could be crushed or punctured.  Use a protective case for your project and keep the battery secured and protected inside.
* Don't mount the battery directly to the front or back of the WiFi Pants board.  The power supply can get quite hot when running at full capacity, and can cause the battery to overheat.

### Nickel Metal Hydride (NiMh) and primary cells

WiFi Pants can work with off-the-shelf NiMh and primary (disposable alkaline and carbon-zinc) batteries.  
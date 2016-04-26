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
* If the battery comes with a JST PH connector, make sure the polarity is correct before plugging it into the WiFi Pants
* Use strain reliefs where possible to prevent battery wires from being yanked off the board
* Tape over exposed battery connections, specifically the battery + connections on the bottom of the Pants board after the connector is soldered
* Don't put the battery in a place where it could be crushed or punctured.  Use a protective case for your project and keep the battery secured and protected inside.
* Don't mount the battery directly to the front or back of the WiFi Pants board.  The power supply can get quite hot when running at full capacity, and can cause the battery to overheat.

### Nickel Metal Hydride (NiMh) and primary cells

WiFi Pants can work with off-the-shelf NiMh and primary (disposable alkaline and carbon-zinc) batteries.  These tend to be safer than LiPo and are more readily available, but don't have as much capacity for their weight and size and don't come in as many shapes.

For NiMh batteries, please use only 3 cells.  NiMh cells are nominally 1.2V.  But when freshly charged they can reach 1.4V each, which would push the voltage well over 5V in a 4 cell pack.

1.5V alkaline and zinc batteries should also be used in 3 cell packs.  These cells may be used in a 2 cell pack but may shut down prematurely due to the 2.7V undervoltage lock-out.  This lock-out can be disabled by desoldering R8 and R9.

I have used the [3 AAA battery pack from Adafruit](https://www.adafruit.com/products/727) extensively.  It comes with a JST PH plug which fits directly with the one provided in the WiFi Pants kit.  A fresh pair of low self discharge NiMh AAAs lasts a little over 2 hours on a charge powering a Pi Zero and small LED matrix display and actively using WiFi.  [Similar 3 AA packs are available](https://www.adafruit.com/products/771) which can provide much longer run times, but don't come with the plug already on the end of the wires.

## Control options

If you want a switch or some other way to turn the WiFi Pants power supply on and off, there are a couple of options:

### Always on / no switch

The default is for the power supply to turn on when a battery is connected.  If you want the WiFi Pants to power up the Raspberry Pi as long as a battery is connected, then you're good to go.

### Battery power switch

Not recommended, but you can use a power switch between the battery and WiFi Pants battery input.  Some battery holders have a built-in switch that works this way.  This is likely fine if the load on the 5V is being kept low, but might cause the switches to overheat or battery input to sag when heavily loaded.

### Logic power switch

The Pants power supply has a logic level control that can be used with any type of switch.

Simply put a switch between pins 1 and 2 of the Power/UART header.  The power supply will be turned off when the switch is closed.

This does mean that the WiFi Pants board is still "live" when the battery is attached, only 100uA is drawn from the battery as a result of the pull-up resistor while turned off.

WARNING: the /SHDN pin is part of the undervoltage lock-out circuit.  Do not actively drive this signal or add external pull-ups, pull-downs, or other loading.  The resistors on both sides of this signal control the UVLO on and off voltages.  Use only open drain logic if you use external logic like a microcontroller to control the supply.


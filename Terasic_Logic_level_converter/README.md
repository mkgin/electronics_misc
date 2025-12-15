# Altera DE0-Nano TTL logic level converter for 40PIN_GPIO

It pPlugs into the Altera Cyclone IV ["DE0-Nano" board from Terasic](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=139&No=593#contents)

It uses the Texas Instruments [TXS0108EPWR](https://www.ti.com/lit/gpn/txs0108e) Eight-bit bidirectional voltage-level shifter for open-drain and push-pull applications.

![JLCPCB render](images/JLCPCB_render_20251215_small.png)

[Schematic](images/schematic.pdf)

## Setup

* Plugs into one of the 40 pin GPIO headers of the DE0 Nano.
  * GPIO-0 (JP1) or GPIO-1 (JP2)
  * Can use a Female connector on the end of the board to plug directly to the 40 Pin GPIO or use a 40 pin ribbon cable to a male 40 pin header or IDC connector.
* +3.3 volts from the GPIO connector is used for the low side of the level shifter.
* the high side can be powered externally or with from +5V from the GPIO connector by setting a jumper.
* A 4.7k pulldown resistor for OE is selectable by jumper. OE needs to be logic high for the logic level converters to operate.
* 4 bits of the level converter were unused by on th GPIO, they are available from the headers.

### Pinout

## Notes / TODO

* The PCB ground fill isn't perfect

* Next time, use the JLCPCB DFM rules checker on their website
  * warnings about thin line width for lots of the text for the silkscreen.
    * Text width was 0.1mm, if I click "update thickness according to size", it changes to 0.125mm.
      Don't remember what the limits were in JLCPCB DFM tool, 0.125 may be enough, 0.15mm might be best?
  * warnings about Silk screen on vias
  * warnings about Through Hole pads being too close to SMT pads
    * apparently solder can wick up through a hole and end up shorting to the pad, I don't see this as realistic, I will hand solder the THT parts
    * sometimes this check mistakes vias for through hole compent pads and resulting in lots of warnings
  * No mounting holes, JLPCB needs to add a bit extra to the board if they will do assembly. 

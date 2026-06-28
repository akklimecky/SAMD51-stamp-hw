# MCU Stamp: SAMD51J Variant
The Stamp was created to allow the integration of microcontrollers into designs without having to solder small-pitch components or replicating external supporting circuitry.

The Stamp is powered by a 5V supply or LiPo/Li-Ion battery. The stamp will take care of selecting the power source and charging the battery.

The castellated edges with **2mm pitch** can be hand-soldered directly to a carrier board. Footprints for multiple EDA tools can be found [here](https://github.com/solderparty/rp2xxx_stamp_footprints).

# Features
At just 1 by 1 inch (25x25mm), the stamp offers some modest features:

- 300mA 3.3V LDO *
- 30 GPIOs broken out
- LiPo supply and charging circuit (with charging LED) *
- USB broken out
- SWD broken out
- Reset button
- 32.7kHz Crystal *

Note: The design offers pin compatible replacement part options with different specs for parts noted with a *.

And everything that comes with the ATSAMD51J itself:

- Cortex M4 Core running at 120MHz
- Floating point support with Cortex M4 DSP instructions
- 512kB flash, 192kB RAM
- 6 hardware SERCOM (I2C, SPI, or UART)
- 22 PWM outputs

# Inspiration
This project was inspired by the [RP2XXX stamp form factor for microcontrollers](https://www.solder.party/docs/rp2xxx-stamp-related/) made by SolderParty. This stamp design is intended to be pin-compatible with the standard 40-pin 25x25mm stamp footprint. 

# Design Choices and Constraints
While the original RP2XXX Stamps were designed to be off-the shelf MCU modules for hobbyist design, this Stamp was made with the intention of being hand-populated with multiple BOM variants for different applications needing different amounts of support, and to save on cost (e.g. variants without LiPo support). 

Unlike the RP2XXX line, the SAMD MCU features onboard flash, which can be written to using the SWD interface (or USB with a UF2 bootloader). As such, the BOOTSEL pin (adjacent to RESET) is unused for this design. 

Several of the part choices were made simply due to what I had on hand, rather than what would be most compact and convenient for the design as a saleable product (e.g. using QFP package for SAMD rather than QFN; using 0603 passives rather than 0402). I plan to use these for rapid prototyping of and modularizing more complicated designs which feature microcontrollers, and need that portion of the design to be proven out to make development of the rest of the system easier. 

That being said, I would love to see a variant, branch, or fork of this project that uses the 64-QFN package for the SAMD51 and 0402 passives. 
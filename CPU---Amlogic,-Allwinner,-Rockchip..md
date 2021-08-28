# CPU - Amlogic, Allwinner, Rockchip.

Many, many ATV's on the market exist with slight variations of each other. A LCD change here, some LED's added there, but they all have a single constant. Every single ATV you find on the market has a CPU made by these 3 fabs. So that narrows it down, it has to be a CPU by these guys, so lets go over them.

## Amlogic. The only one that matters.

Amlogic processors are the core of the current MAD development today, I've been informed its because of a well documented, open source bootloader and chip designs making it much easier to work on and debug when issues arise. The other 2 CPU makers don't offer this so it helps make the decision a no brainer. Second is performance. Amlogic is more powerful and works better in every test then Allwinner and Rockchip for the same price.. I say this because Allwinner and Rockchip are cheaper and look like a worthwhile investment if you are looking to get multiple ATV's. Until they don't work. 

## Allwinner and Rockchip.

Just don't. 

# So.. what chip to pick?

We have settled on Amlogic as the chip to use, but what chip do we use moving forward? Looking at the [Amlogic Wiki](https://en.wikipedia.org/wiki/Amlogic) we see that the S905W, S905X and S912 are using the 28nm process and are over 6 (nearly 7!) years old. The reason ATV's are stopping production isn't because people aren't buying them, its simply the chips are no longer being made!

Here's where we hit a dilema, due to (what I guess is) chip shortages and simply the ability of these chips. The newer chips are more expensive. This makes sense but isn't good when looking to reduce the box cost as much as possible.

In order of release date:

- **S922X** - 12nm process - Q4 2017 Release date.
- **S905Y2** - 12nm process - Q4 2018 Release date. 
- **S905X2** - 12nm process - Q3 2019 Release date.

These look like the best candidates, however.. One thing I notice is the ISA is no longer ARM and switched to 1GbE for all of these ATV's. Until some are tested ability to use these is unknown.
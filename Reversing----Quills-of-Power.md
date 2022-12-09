# Quills of Power

## 1. Finding the map [.py]

When the program is viewed in [HxD](https://mh-nexus.de/en/hxd/), the flavour text (quills of power.... seeds... map) is found. Above it is "STF 2022", and between these is a very suspicious hex stream...

<img src="https://user-images.githubusercontent.com/75621575/206715023-c8f5d2f4-f06e-49ef-a9d2-458b3374384c.png" width="600">

The magic header of a zip file (PK..) is there and the document inside is map.py! Save this hex stream into another file and extract map.py.


## 2. Finding the seeds [of truth]
I have python installed so there was no problem opening it in IDLE to see the code. 


<img src="https://user-images.githubusercontent.com/75621575/206716762-6e27b957-6191-43a0-9e6f-3caaa7c657ef.png" width="600">


A variable is called "seeds", printing it we get the lat and long of a location (in fact the place to get in touch with GovTech, at Mapletree Business City), which is in essence 2 floats.


## 3. Finding the quills of power [flag]

Slapping qop_vault into [Ghidra](https://ghidra-sre.org/) we find a  hex stream is decrypted and printed. The bits used to decrypt this hex stream come from a srand() call and a rand() call, functions that aid in generation of random bits in C.

<img src="https://user-images.githubusercontent.com/75621575/206717325-1fae6db7-fed4-4a4f-b9bc-fc0d83b2bfac.png" width="1000">


The rand() call generates the random bits after the srand() call first specifies the seed... SEED! But aren't there 2? and how does rand()/srand() work?

A few attempts to simulate rand() and srand() with a few ways to convert the 2 floats into integers and calculating the bits to xor fails.


<img src="https://user-images.githubusercontent.com/75621575/206717895-b20ed014-ae3b-4786-ad11-a9c5e6d1686d.png" width="1000">

A more careful analysis of the code reveals that the srand() and rand() functions are called twice, and the original seeds used for randomisation are in fact "STF" and "2022" in the program. 

These are not the right seeds. This inspires us to directly patch the binary. Replacing them with a 32-bit form of the 2 floats using [this tool](https://www.h-schmidt.net/FloatConverter/IEEE754.html), and keeping in mind little endian, running the program gives the flag!


<img src="https://user-images.githubusercontent.com/75621575/206718138-7c7beafd-c45e-49b8-97d9-d2ffeaf5e21f.png" width="600">

This is the disassembly of the 2 seeds after the binary is patched. Ghidra does read these floats as the lat and long provided, but the float for the longitude is not exactly what was given, simply because there is not enough precision in 32 bits to represent it fully.



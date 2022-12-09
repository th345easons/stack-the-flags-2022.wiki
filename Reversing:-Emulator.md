# Emulator

## 0. Description of hash_redacted.png

<img src="https://user-images.githubusercontent.com/75621575/206720281-edecea05-f579-4612-a7de-bfa11d9dd87a.png" width="600">

Self-explanatory. We want to find the reverse of that hash, and so we want to reverse the program to find the hash algorithm.


## 1. Description of emulator.jar

When the file is opened (after downloading Java...) the program starts with a screen of random cells, followed by a h34rtbr34k screen, then we are faced with the hash program.

Trying to input "S" directly doesnt work, instead press up/down to change character and left/right to change place (kinda like a controller... or [brainf**k](https://en.wikipedia.org/wiki/Brainfuck)).

A quick scroll shows there are 20 spaces and 64 possible choices. These choices are ascii value 32 through 95. 

I also noted that the initial blank is suspicious as clicking up and down once each does not return to the initial blank.


## 2. Disassembly of emulator.jar

Quick search for java disassembler leads to [jd-gui](http://java-decompiler.github.io/) which disassembles the .jar into a main .class and 4 other classes. So of course we just want to find where the hashing algorithm is hiding... but it is hard to find. So we try to search the program in more detail...

### d.class

<img src="https://user-images.githubusercontent.com/75621575/206721393-52156a5f-d9f1-4b7c-8741-6f4ff82b3b2a.png" width="600">

A list of 8 integers which seem to be bitmasks of some kind (e.g. 0xff,0xff00,...). Maybe it's for colours? RR/GG/BB?

### b.class

<img src="https://user-images.githubusercontent.com/75621575/206721588-8c5eb6c5-f25b-4309-ba57-0331f1b55ae1.png" width="600">

Implemented keylistener, which keeps tracks of what buttons are pressed. It shows that it tracks presses of R, up/down/left/right and 1/2/3/4, but 2/3/4 seem to do nothing. Up/down/left/right/1/2/3/4 are loaded into the ones/twos/... places of paramInt. Of note 1 is at the **sixteen**'s place.

### a.class

<img src="https://user-images.githubusercontent.com/75621575/206724986-4a268c08-6174-4400-b178-cbecff854846.png" width="800">

Management and manipulation of the saved data. There are 1024 shorts for a.a, 512 shorts for a.b, and 1 short for a.c. The information of key presses is saved in a.c and is accessed by input of **1535** in a.a. Similarly a.b and a.a are accessed and written to by various functions in a.class.

<img src="https://user-images.githubusercontent.com/75621575/206725208-c91f6564-b54a-422c-9988-00e5b9927b53.png" width="400">

A function (minimised in first image) randomises the values in a.a, a.b and a.d. Such random values is reminiscent of the first screen, where the colours arent the same each time it is booted.

<img src="https://user-images.githubusercontent.com/75621575/206725463-807ac33a-1996-4751-b7db-021fd0703fef.png" width="600">

There is also a function (minimised in first image) which chops a string of hexadecimal digits into 6 digits each and stores them in a.d, also an array of shorts. The use of this was not immediately clear to me.

### c.class

<img src="https://user-images.githubusercontent.com/75621575/206726015-34208eda-f047-4c28-9d65-5529afc530be.png" width="400">

This one is weirder. Among some shorts and bools, we have a longgg string of hexadecimal digits. The number of digits is a multiple of 6, so in all likelyhood it gets chopped into sixes into the a.d array.

### Main class

<img src="https://user-images.githubusercontent.com/75621575/206727375-2037cfb1-013e-4eee-b68c-5848041006dd.png" width="600">

On boot, we run main(), which creates the window/graphics, and runs run(). 



run() also buffers frames with calculation with BufferStrategy and BufferedImage. Each tick is 400ths of a second, computed by b1, and when a few ticks are processed the graphics are updated per frame, counted by b2. 

So the part before each frame is probably just the graphics, the code for the hashing algorithm should be done each tick.

<img src="https://user-images.githubusercontent.com/75621575/206728194-28545acb-b61f-4ac0-a271-ec1c75e7de91.png" width="600">

The program takes a short and converts it into j (8bits), k,m,n (3 bits each) and i1 (short). Then it manipulates memory based on the value of k.... and the methods of manipulation are strangely familiar and basic! 

<img src="https://user-images.githubusercontent.com/75621575/206728658-8dffbd35-3211-4249-9b0b-f9897cf4f8c1.png" width="500">

Addition, subtraction, multiplication, division, xor, and, or, left shift, right shift, and even ways to read (j=24) and write (j=25) to the memory set up in a.class. 

Each case is a different instruction for an architecture! So that long string of hexadecimal digits is hiding "[Assembly](https://en.wikipedia.org/wiki/Assembly_language)" code, they are instructions for a different [https://en.wikipedia.org/wiki/Instruction_set_architecture](https://en.wikipedia.org/wiki/Assembly_language)!

But the instructions are not exactly those of x86 since the manipulation of 2 registers and storage in another is not really a single instruction in these. I.e. b[k]=b[m]+b[n] is a three operand instruction which is not normally available in x86.

And all this is confirmed when I realised why the challenge is named "Emulator".


## 3. "Assembly" in emulator.jar

``` 
data = #insert string from emulator disassembly here

instructions = []
for i in range(0,len(data),6):
    instruction = int(data[i:i+6],16)
    instruct = instruction >> 18 & 0x3F
    p1 = instruction >> 15 & 0x07
    p2 = instruction >> 12 & 0x07
    p3 = instruction >> 9 & 0x07
    i1 = (instruction & 0x07FF) - (instruction & 0x0800)
    step = (instruct,p1,p2,p3,i1,i//6)
    '''
    # These are special instructions I emphasized in my code 
    if instruct == 24:
        print("READ")
    if instruct == 25:
        print("WRITE")
    if instruct == 27:
        print("JUMP")
    elif (instruct==29 and p2==7):
        print("JUMP", i//6+i1+1)
    elif instruct==29 or (instruct==30 and p2!=7):
        print("JUMPIF",i//6+i1+1)
    elif instruct==30 and p2==7:
        print("DONT JUMP")
    '''
    print(step)
    instructions.append(step)
print(len(data))
 ```

I wrote some python code to analyse the string of hexadecimal digits. 

``` 
(48, 6, 7, 0, 256, 0)
(48, 1, 7, 0, 0, 1)
(25, 1, 7, 0, 0, 2)
(29, 5, 7, 0, 149, 3)
(29, 5, 7, 0, 1, 4)
(0, 0, 0, 0, 0, 5)
(29, 5, 7, 0, 2, 6)
(29, 7, 7, 7, -2, 7)
(0, 0, 0, 0, 0, 8)
(48, 6, 6, 0, 1, 9)
 ```

Printed above are the first 10 instructions. The first number is j which gives the instruction to use (or the "[opcode](https://en.wikipedia.org/wiki/Opcode)"), the next 3 numbers determine the variables/[registers](https://en.wikipedia.org/wiki/Processor_register) that are manipulated, and finally the last number is just a counter to keep track of the numerical order of the instructions.

The assembly code must also decide what to do with each button press, so the code must effectively have a if-else for each button press. And pressing 1 probably starts the hashing process.

```
READ
(24, 0, 7, 2, 1535, 17)
(56, 1, 0, 0, 1, 18)
JUMPIF 31
(29, 7, 1, 0, 11, 19)
[shortened for brevity]
(56, 1, 0, 0, 2, 31)
JUMPIF 44
(29, 7, 1, 0, 11, 32)
```

First we find the constant **1535** at instruction 17, which, as we saw in the disassembler, is the "memory address" of a.c, which gives the keys currently pressed. We see this short is load into b[2]. 

Then, the code has several if-else checks (using opcode 29) to check if each key is currently depressed and what to do if they are. Instruction 18 takes the AND of b[2] and 1 and puts it in b[1], and instruction 30 will jump (and skip instructions 20 to 30) if b[1] is 0. So these are instructions that only happen if the ones place of b[2] is 1, i.e. when up is pressed. Similarly at instruction 31 and 32 we check the twos place. 

```
(56, 1, 0, 0, 16, 71)
JUMPIF 74
(29, 7, 1, 0, 1, 72)
JUMP 83
(29, 5, 7, 0, 9, 73)
```

We find the instructions when "1" is pressed (AND for b[2] and 16) at instruction 71. It jumps straight to instruction 83.

```
(48, 6, 6, 0, 1, 83)
WRITE
(25, 5, 6, 7, -1, 84)
(48, 6, 6, 0, 1, 85)
WRITE
(25, 0, 6, 7, -1, 86)
(48, 6, 6, 0, 1, 87)
WRITE
(25, 1, 6, 7, -1, 88)
(48, 6, 6, 0, 1, 89)
WRITE
(25, 2, 6, 7, -1, 90)
(48, 2, 7, 0, 42, 91)
(48, 0, 7, 0, 20, 92)
(49, 0, 0, 0, 1, 93)
READ
(24, 1, 0, 2, 1104, 94)
(49, 1, 1, 0, 32, 95)
(56, 1, 1, 0, 63, 96)
(42, 2, 2, 1, 512, 97)
(60, 2, 2, 0, 1, 98)
JUMPIF 93
(30, 7, 0, 7, -7, 99)
(32, 0, 2, 7, -512, 100)
(48, 2, 7, 0, 256, 101)
(49, 2, 2, 0, 1, 102)
(60, 1, 0, 0, 7, 103)
(42, 0, 0, 1, 512, 104)
(61, 1, 0, 0, 9, 105)
(42, 0, 0, 1, 512, 106)
(60, 1, 0, 0, 8, 107)
(42, 0, 0, 1, 512, 108)
JUMPIF 102
(30, 7, 2, 7, -8, 109)
(32, 2, 0, 7, -512, 110)
(48, 0, 7, 0, 20, 111)
(49, 0, 0, 0, 1, 112)
JUMP 132
(29, 5, 7, 0, 18, 113)
READ
(24, 1, 0, 2, 1104, 114)
(49, 1, 1, 0, 32, 115)
(56, 1, 1, 0, 63, 116)
(42, 2, 1, 2, 1024, 117)
(56, 1, 2, 0, 63, 118)
(48, 1, 1, 0, 32, 119)
(48, 1, 1, 3, 1792, 120)
WRITE
(25, 1, 0, 2, 1204, 121)
JUMPIF 112
(30, 7, 0, 7, -11, 122)
READ
(24, 2, 6, 7, -1, 123)
(48, 6, 6, 7, -1, 124)
READ
(24, 1, 6, 7, -1, 125)
(48, 6, 6, 7, -1, 126)
READ
(24, 0, 6, 7, -1, 127)
(48, 6, 6, 7, -1, 128)
READ
(24, 5, 6, 7, -1, 129)
(48, 6, 6, 7, -1, 130)
JUMP
(27, 7, 5, 0, 0, 131)
(48, 6, 6, 0, 1, 132)
WRITE
(25, 5, 6, 7, -1, 133)
(48, 6, 6, 0, 1, 134)
WRITE
(25, 0, 6, 7, -1, 135)
(48, 6, 6, 0, 1, 136)
WRITE
(25, 1, 6, 7, -1, 137)
(32, 0, 2, 7, -512, 138)
(60, 1, 0, 0, 7, 139)
(42, 0, 0, 1, 512, 140)
(61, 1, 0, 0, 9, 141)
(42, 0, 0, 1, 512, 142)
(60, 1, 0, 0, 8, 143)
(42, 0, 0, 1, 512, 144)
(32, 2, 0, 7, -512, 145)
READ
(24, 1, 6, 7, -1, 146)
(48, 6, 6, 7, -1, 147)
READ
(24, 0, 6, 7, -1, 148)
(48, 6, 6, 7, -1, 149)
READ
(24, 5, 6, 7, -1, 150)
(48, 6, 6, 7, -1, 151)
JUMP
(27, 7, 5, 0, 0, 152)
```

Now we have to analyse this. There are some features that guide the control flow which are worth pointing out.

### A. For loop
The for loop is done by using opcode 48 to effectively load b[2] with a constant, opcode 49 to subtract 1 from b[2], and opcode 30 to jump back to previously mentioned opcode 49 instruction until b[2]==0. The number of times the for loop runs is the number loaded into b[2]. In these cases, 20, 256, 20. The 20 is for each character in the input and the output. The 256 is a number chosen for the hash algorithm.

### B. Functions
A function (instructions 132-152) is called by instruction 113 to manipulate b[2]. To call it, the registers were put to the stack before the function was called, and were moved back to the registers before jumping using the address in b[5]. b[6] also decrements when a value in stack is used and increments when a value is saved into the stack. b[5] tends to save the instruction number to return to and b[6] is the address of the stack we are at.

With these I figure out roughly how the input is hashed. In psuedo-code:

```
def shift(n):
    m = n<<7
    n = (n^m)&0xffff
    if n>32767: #all this to recreate the >>>9 in java but not in python
        m = rshift(n-65536,9)
    else:
        m = rshift(n,9)
    n = (n^m)&0xffff
    m = n<<8
    n = (n^m)&0xffff
    return n &0xffff

inp = #insert 20 string character here

if len(inp)!=20: #a check for the input
    print("length wrong!")

inp = [ord(inp[i])-32 for i in range(20)] #converts the inp to 0 to 63
#print(inp) checker

xo = 42 #initialised by program
for ind in range(20):
    xo = xo^inp[19-ind]
    xo = xo<<1
    print(inp[19-ind],bin(xo),bin(inp[19-ind])) #initial creation of xo by the input

for _ in range(256):
    xo = shift(xo) #256 shifts of xo
    
op = []
for ind in range(20): #output is generated byte by byte from the back
    xo = shift(xo)
    byte = inp[19-ind]
    xo = xo^byte
    op.append(xo & 0x3f)

output = "" #prints output in ascii char to check with emulator
for ind in range(20):
    output += chr(op[19-ind]+32)
print(output)
```

Some issues were faces when writing this, but i noticed that the inputs 20 spaces lead to an all spaces hash, and also the input of 19 spaces with a J finally caused the value of xo to be 0 as it entered the final for loop. The helped with the troubleshooting (which was the implementation of >>>9 into python.)

## 4. Unhashing the hash

The way I approached this, is that I realised that the range of xo is very small. As a short, there are only 65536 possible values, and the hash is determined for any value of xo once it reaches the final for loop. After which xo is manipulated by each input byte and shifted again.

For each byte, xo is first hashed with the input byte, then shifted. To do the same with the output byte, the output byte simply needs to be hashed with xo. The new xo is also the new hashed byte, but it is a short and the byte is only a 6-bit integer. The remaining bits must be retained from previous xo.

This leads to the code:

```
#decryption by bruteforcing x
op = [63,45,31,27,38,23,51,20,0,14,15,54,34,52,41,38,26,34,7,0]

for xo in range(65536):
    plain = []
    for ind in range(20):
        yo = xo
        new_byte = op[19-ind]^yo
        xo = shift(op[19-ind]+(xo//64)*64)
        plain.append(new_byte&0x3f)
    plaintext = ""
    for ind in range(20):
        plaintext += chr(plain[19-ind]+32)
    if plaintext[:2]=="ST" and plaintext[-1]=="]":
        print(plaintext)
```
Which unfortunately actually spits out 2 possible flags (because xo was not correctly computed). It is trivial to check which works.
This page contains the hex codes for uplink commands sent to the payload, as well as a guide as to how commands should be sent. These commands are used to trigger a ballast drop, or a cutdown.
# Keys
This makes up the first half of the command. The key specifies what module is being addressed.

### Ballast:
UTF-8: BALL

HEX  : 42414C4C

### Cutdown:
UTF-8: CUTD

HEX  : 43555444

# Commands
This makes up the second half of the command. The command determines what is being done with the addressed module.

### Request:
UTF-8: REQU

HEX  : 52455155

### Confirm:
UTF-8: CONF

HEX  : 434F4E46

# How to Send Commands
To begin a ballast or cutdown, a request is sent to the desired module. The payload will read messages at the beginning of each packet. The payload will set the value of the BALL or CUT fields to 0xAC(acknowledge) once it receives a request. A confirmation command can then be sent within the next five minutes to initiate a ballast or cutdown.


Commands take the format of (KEY)(COMMAND), all possible commands are listed below:
### Ballast-Request
UTF-8: BALLREQU

HEX  : 42414C4C52455155

Request a ballast drop. When the payload receives this message, the BALL field in the next packet will be set to 0xAC.

### Ballast-Confirm
UTF-8: BALLCONF**?** (?= 0-F)

HEX  : 42414C4C434F4E460**?** (?= 0-F)

Confirm a ballast drop on the specified address(N). Send this command when the packet shows BALL=0xAC.

NOTE: The ballast-confirm command is 9 bytes long (as opposed to the normal 8) the final byte denotes the address of ballast to drop.

### Cutdown-Request
UTF-8: CUTDREQU

HEX  : 4355544452455155

Request a cutdown. When the payload receives this message, the CUT field in the next packet will be set to 0xAC.


### Cutdown-Confirm
UTF-8: CUTDCONF

HEX  : 43555444434F4E46

Confirm a cutdown request. Send this command when the packet shows CUT=0xAC.

# Example Sequences
### Drop ballast 4
Send: BALLREQU (Ballast-Request)

Look for in packet: BALL = 0xAC

Send: BALLCONF4 (Ballast-Confirm on line 4)

Look for in packet: BALL = 0x01 - 0x04 for result of ballast drop (see [Packet](https://github.com/keleuk/GlobalCircuit/wiki/Packet))

### Cutdown
Send: CUTDREQU (Cutdown-Request)

Look for in packet: CUT = 0xAC

Send: CUTDCONF (Cutdown-Confirm)

Look for in packet: CUT = 0x01 - 0x05 for result of cutdown (see [Packet](https://github.com/keleuk/GlobalCircuit/wiki/Packet))


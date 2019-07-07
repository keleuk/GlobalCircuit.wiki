This page contains the hex codes for uplink commands sent to the payload, as well as a guide as to how commands should be sent. These commands are used to trigger a ballast drop, or a cutdown.
# Keys
This makes up the first half of the command. The key specifies what module is being addressed.

### Ballast:
0xF0 0x9F 0x92 0xB0

### Cutdown:
0xE2 0x9C 0x82 0x20

# Commands
This makes up the second half of the command. The command determines what is being done with the addressed module.

### Request:
0xF0 0x9F 0x99 0x83

### Confirm:
0xF0 0x9F 0x91 0x8D

# How to Send Commands
To begin a ballast or cutdown, a request is sent to the desired module. The payload will read messages at the beginning of each packet. The payload will set the value of the BALL or CUT fields to 0xAC(acknowledge) once it receives a request. A confirmation command can then be sent within the next five minutes to initiate a ballast or cutdown.


Commands take the format of (KEY)(COMMAND), all possible commands are listed below:
### Ballast-Request
0xF0 0x9F 0x92 0xB0 0xF0 0x9F 0x99 0x83

Request a ballast drop. When the payload receives this message, the BALL field in the next packet will be set to 0xAC.

### Ballast-Confirm
0xF0 0x9F 0x92 0xB0 0xF0 0x9F 0x91 0x8D 0x0N (N= 0-F)

Confirm a ballast drop on the specified address(N). Send this command when the packet shows BALL=0xAC.

NOTE: The ballast-confirm command is 9 bytes long (as opposed to the normal 8) the final byte denotes the address of ballast to drop.

### Cutdown-Request
0xE2 0x9C 0x82 0x20 0xF0 0x9F 0x99 0x83

Request a cutdown. When the payload receives this message, the CUT field in the next packet will be set to 0xAC.


### Cutdown-Confirm
0xE2 0x9C 0x82 0x20 0xF0 0x9F 0x91 0x8D

Confirm a cutdown request. Send this command when the packet shows CUT=0xAC.

# Example Sequences
### Drop ballast 4
Send: 0xF0 0x9F 0x92 0xB0 0xF0 0x9F 0x99 0x83 (Ballast-Request)

Look for in packet: BALL = 0xAC

Send: 0xF0 0x9F 0x92 0xB0 0xF0 0x9F 0x91 0x8D 0x04 (Ballast-Confirm on line 4)

Look for in packet: BALL = 0x01 - 0x04 for result of ballast drop (see [Packet](https://github.com/keleuk/GlobalCircuit/wiki/Packet))

### Cutdown
Send: 0xE2 0x9C 0x82 0x20 0xF0 0x9F 0x99 0x83 (Ballast-Request)

Look for in packet: CUT = 0xAC

Send: 0xE2 0x9C 0x82 0x20 0xF0 0x9F 0x91 0x8D (Cutdown-Confirm)

Look for in packet: CUT = 0x01 - 0x05 for result of cutdown (see [Packet](https://github.com/keleuk/GlobalCircuit/wiki/Packet))


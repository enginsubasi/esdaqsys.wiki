All lines end with \r\n

# Command set

## Generic

### Control query
->AT

<-OK

### Reset
->AT+RST

<-OK

### Bootloader trigger
->AT+BFCLR

<-OK

## Data Acquisition

### Digital direction
->AT+DD=1-O,4-O,3-I (Channel numbers and types. O: Output, I: Input)

<-OK

### Digital write
->AT+DW=1-1,4-0,3-1 (Channel numbers and values)

<-OK

### Digital read
->AT+DR=0,5,9 (Channel numbers)

<-+DR=0-1,5-1,9-0 (Channel numbers and values)

### Analog write
->AT+AW=1-555,2-1020 (Channel numbers and values)

<-OK

### Analog read
->AT+AR=1,2,6 (Channel numbers)

<-+AR=1-300,2-900,3-3000 (Channel numbers and values)
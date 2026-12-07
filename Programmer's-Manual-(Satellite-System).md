<img width="201" height="180" alt="Zenith Icon Color" src="https://github.com/user-attachments/assets/027295bb-7bc3-446a-9e22-6ef83ec5c114" />

# Satellite System Programmer's Manual
This manual documents the functions, data types, and interfaces in the satellite system's source code. It is meant to help future programmers understand, modify, and extend the system by explaining how the code is designed and implemented.

The manual is split into two sections:

- **Satellite System source code**
- **Ground Station System source code**

Each serves a different function in the mission, so each uses its own functions, data types, interfaces, algorithms, and logic. Any differences between the two are noted in the relevant section.

The code for the Satellite is written in C and C++ language, feel free to refer to this [C Tutorial][1] and [C++ Tutorial][2] for more help.   

## Development Methodology 

### A Typical Workflow

1. **Pull** the latest changes so you start from the most recent version.
2. Make your changes on your computer. If the work is large or unfinished, it is suggested to do it on a **feature branch** rather than `main`.
3. **Commit** your changes with a clear message describing what you changed and why.
4. Complete the [Pre-Commit Check][3] in the [Repository Conduct Guide][4] .
5. **Push** your commits to GitHub.

### Tips for Beginners

- **Commit often.** Small commits with clear messages are easier to understand and easier to undo than one huge commit.
- **Pull before you start working.** This reduces the chance of conflicts with a teammate's changes.
- **Do not panic if something goes wrong.** Because Git keeps a history of every change, almost anything can be recovered. If you are unsure, ask the team before trying to fix it yourself.
- If Git won't let you switch branches because of unsaved changes, commit them or stash them first.

## Source Libraries 

### Comhand.h

#### argToDirection( )
 
```cpp
static direction argToDirection(argument_id arg)
```
 
<u>Function:</u>
Converts a command argument token into a rotation direction value\
 
<u>Parameter:</u>\
_argument_id __arg___: The command argument token that you will wish to convert to a direction.\
 
<u>Implementation:</u>\
Returns *CW* if *arg* is *ARG_CW*. Any other value, including *ARG_CC*, returns *CC*. Used in the *commhand_mock( )* function to convert the direction argument of the **RUN** command before it is passed to *run_wheel_mock( )*.
 
<u>Notes:</u>\
This is a static function which is located only in the .cpp file of the source code rather then being located in the .h file for **Comhand**. Because *CC* is the default, this function does not validate its input. The caller is expected to confirm that the argument is either *ARG_CC* or *ARG_CW* first, as *commhand_mock( )* does.
 
&nbsp;

#### is_axis( )

```cpp
static bool is_axis(argument_id a)
```
 
<u>Function:</u>
Determins if a given command argument token is an axis token\
 
<u>Parameter:</u>\
_argument_id __a___: The command argument token that you will wish to know if it is an axis token.\
 
<u>Implementation:</u>\
Used in the commhand_mock function to find if a given command argument token is accetable in the system's grammer and language for the **RUN** and **STOP** commands. Returns true if *a* falls in the range from *ARG_X* to *ARG_Z*.
 
<u>Notes:</u>\
This is a static function which is located only in the .cpp file of the source code rather then being located in the .h file for **Comhand**. The range check depends on *ARG_X*, *ARG_Y*, and *ARG_Z* being defined next to each other, in that order, in *argument_id*. Reordering that enum will break this function.

&nbsp;

&nbsp;
 
#### find_command( )
 
```cpp
static command_id find_command(const char *tok)
```
 
<u>Function:</u>
Searchs though the command table to determine if a given command token is located in the command tabel\
 
<u>Parameter:</u>\
_const char ___*tok____: The command token that you will wish to find in the command table.\
 
<u>Implementation:</u>\
Used in the parsing fucntion to find if a given command token is accetable in the system's grammer and language. Compares *tok* against each name in *command_table* using *strcmp( )* and returns the matching *command_id*, or *CMD_UNKNOWN* if there is no match.
 
<u>Notes:</u>\
This is a static function which is located only in the .cpp file of the source code rather then being located in the .h file for **Comhand**. Matching is case-sensitive. The recognized commands are currently **Run**, **Stop**, **Help**, and **Set**. __(Fall 2026 Update)__ Commands are subject to change throughout development.

&nbsp;

#### find_argument( )

```cpp
static argument_id find_argument(const char *tok)
```
 
<u>Function:</u>
Searchs though the arguments table to determine if a given command argument token is located in the arguments tabel\
 
<u>Parameter:</u>\
_const char ___*tok____: The argument token that you will wish to find in the command arguments table.\
 
<u>Implementation:</u>\
Used in the parsing fucntion to find if a given command argument token is accetable in the system's grammer and language. Compares *tok* against each name in *argument_table* using *strcmp( )* and returns the matching *argument_id*, or *ARG_UNKNOWN* if there is no match.
 
<u>Notes:</u>\
This is a static function which is located only in the .cpp file of the source code rather then being located in the .h file for **Comhand**. Matching is case-sensitive. The recognized arguments are currently **X**, **Y**, **Z**, **CC**, **CW**, **Safe**, **Standby**, and **Sci**. __(Fall 2026 Update)__ Arguments are subject to change throughout development.

&nbsp;

#### read_input( )

```cpp
bool read_input(char* buf, size_t buf_size)
```
 
<u>Function:</u>
Used to read one line of user input from the serial port into a character string and returns a boolean value to denote success.\
 
<u>Parameter:</u>\
__char* _buf___: A charater sting to place input from the user. It is cleared before being filled.\
_size_t ___buf_size____: The total size of the string buffer in bytes, including the null terminator. At most *buf_size - 1* characters are read.
 
<u>Implementation:</u>\
Clears *buf*, then reads from *Serial* until a newline is received, *buf_size - 1* bytes have been read, or the serial read times out. The newline is not stored and a trailing carriage return is removed, so both *\n* and *\r\n* line endings are accepted. The result is always null-terminated and is later parsed by the system's program in the main file. Returns true if the line contains at least one character, and false if the line was empty.

&nbsp;

#### parse_command( )

```cpp
int parse_command( const char *input, command_t *cmd)
```
 
<u>Function:</u>\
Used to tokenize and parse a raw command string to a pointer to the correct *command_t* struct. Returns a *int* value based on success 
 
<u>Parameter:</u>\
__const char **input*__: a char sting pointer that represents the raw command sting read\
__command_t **cmd*__: a "blank" command_t struct to be populated with the paresed data
 
<u>Implementation:</u>\
Used to populate a *command_t* struct pointer to be used by the command handling fucntion. Preforms lexical and syntax analyze with the assistance from helper functions and data types with in the library's code. 
 
&emsp;__Initialization__\
&emsp;On entry, *cmd->cmd* is set to *CMD_UNKNOWN* and every slot in *cmd->args* is set to *ARG_NONE*. The input is copied into a 64 byte local buffer (truncated at 63 characters), so *input* is never modified.
 
&emsp;__Command token__\
&emsp;The first space-delimited token is read with *strtok_r( )* and matched using *find_command( )*. A blank input or an unrecognized command returns -1. An unrecognized command also prints `DEBUG: no command match found`.
 
&emsp;__Argument tokens__\
&emsp;Each remaining token is matched using *find_argument( )* and stored in *cmd->args* in the order it was read. If more than *MAX_ARGS* arguments are given, prints `ERROR: too many arguments` and returns -1. If an argument is not recognized, prints `ERROR: unknown argument: ` followed by the token and returns -1. 
 
&emsp;__Return value__\
&emsp;Returns 0 once every token has been read successfully, otherwise -1.
 
<u>Notes:</u>\
The raw input and the token and id of each argument are printed over the serial port as `DEBUG` messages. These are intended for testing and may be removed. On a failure part way through, *cmd* may be left partially filled, so the return value should be checked before the struct is used. Parsing only checks that each token is a known command or argument. It does not check that the arguments make sense for the command, which is left to *commhand_mock( )* or *commhand*. 
 
&nbsp;

#### commhand( )

```cpp
void commhand( command_t *c)
```
 
<u>Function:</u>\
Used to execute a parsed command by dispatching on the command type stored in the *command_t* struct. Handles the *run*, *stop*, and *help* commands, and does nothing for any unrecognized command. Returns no value
 
<u>Parameter:</u>\
__command_t *c*__: a pointer to a *command_t* struct that has already been populated by *parse_command( )*, holding the command type (*cmd*) and up to *MAX_ARGS* arguments (*args*)
 
<u>Implementation:</u>\
Uses a *switch* statement on *c->cmd* to select the correct behavior. Errors are reported over the serial port and the function exits early without changing any hardware state
 
&emsp;__CMD_RUN__\
&emsp;Validates that the axis argument is a nonzero axis value, then looks up the matching *Magnetorquer* with *findMag( )*. If the axis is invalid, prints `ERROR: invalid axis`. If no magnetorquer is found, prints `ERROR: mag not found`. On success, starts the magnetorquer with *begin( )* and sets its torque direction by converting the direction argument with *argToDirection( )*
 
&emsp;__CMD_STOP__\
&emsp;If the axis argument is *ARG_UNKNOWN*, stops every magnetorquer by calling *stop_all_mock( )*. Otherwise, validates the axis argument and looks up the magnetorquer using the same checks and error messages as *CMD_RUN*, then stops that single axis with *stop_mock( )*
 
&emsp;__CMD_HELP__\
&emsp;Prints the help text (*helpTxt*) to the serial port
 
&emsp;__default__\
&emsp;Unrecognized commands are ignored
 
<u>Notes:</u>\
__(Fall 2026 Update)__ This function is declared in the .h file but is **not currently defined**. Its implementation in the .cpp file is commented out, so it cannot be called. Use *commhand_mock( )* instead. The commented out code was also written for the old *arg1* and *arg2* fields of *command_t*, which have been replaced by the *args* array, and it will need to be updated to use *args[0]* and *args[1]*. This function will need to be changed for once more hardware is integrated into the Satellite, will not work as written. *stop_mock( )* and *stop_all_mock( )* are mock functions and should be replaced with real implementations. In *CMD_STOP*, the single-axis branch uses *return* with the result of *stop_mock( )* in a *void* function, while the other branches use *break*. This should be made consistent. In *CMD_RUN*, the *findMag( )* function will not be used come next semester as Magnetorquers will not be used in the Satellite. Understand that commands will change to meet the requirments of this school year.  

&nbsp;

#### commhand_mock( )

```cpp
int commhand_mock( command_t *c)
```
 
<u>Function:</u>\
Used to execute a parsed command by dispatching on the command type stored in the *command_t* struct to the mock hardware handlers. Handles the *run*, *stop*, *help*, and *set* commands. Returns an *int* value based on the result of the command
 
<u>Parameter:</u>\
__command_t *c*__: a pointer to a *command_t* struct that has already been populated by *parse_command( )*, holding the command type (*cmd*) and up to *MAX_ARGS* arguments (*args*)
 
<u>Implementation:</u>\
Uses a *switch* statement on *c->cmd* to select the correct behavior. Errors are reported over the serial port and the function returns -1 without calling a handler. On success the return value of the called handler is returned
 
&emsp;__CMD_RUN__\
&emsp;Validates that *args[0]* is an axis using *is_axis( )*, and prints `ERROR: invalid axis` and returns -1 if it is not. Then validates that *args[1]* is either *ARG_CC* or *ARG_CW*, and prints `ERROR: invalid direction` and returns -1 if it is not. On success, converts *args[1]* with *argToDirection( )* and returns the result of *run_wheel_mock( )* for that axis
 
&emsp;__CMD_STOP__\
&emsp;If *args[0]* is *ARG_NONE*, stops every wheel and returns the result of *stop_all_mock( )*. Otherwise, validates *args[0]* using *is_axis( )*, printing `ERROR: invalid axis` and returning -1 if it is not, then returns the result of *stop_mock( )* for that axis
 
&emsp;__CMD_HELP__\
&emsp;Currently returns 5 as a placeholder value. The help text is not yet printed
 
&emsp;__CMD_SET__\
&emsp;Returns the result of *set_mode( )* called with *args[0]* (e.g. **Safe**, **Standby**, or **Sci**)
 
&emsp;__default__\
&emsp;Unrecognized commands return -1
 
<u>Notes:</u>\
This is the function currently used to handle commands in place of *commhand( )*. *run_wheel_mock( )*, *stop_mock( )*, and *stop_all_mock( )* are mock functions and should be replaced with real implementations come next semester. *CMD_HELP* needs to be updated so that it prints help text that matches the documentation, and the unused *helpTxt* string is a placeholder. *CMD_SET* passes *args[0]* straight to *set_mode( )* without checking that it is a mode argument, so *set_mode( )* is responsible for rejecting values such as an axis, or *ARG_NONE* when no argument is given. Extra arguments beyond the ones used by a command are ignored. Understand that Commands and arguments are subject to  change to meet the requirments of this school year.

### Types.h

#### command_id
 
```cpp
enum command_id : uint8_t
```
 
<u>Function:</u>\
Used to identify which command was parsed from the raw command string. Stored in the *cmd* field of the *command_t* struct and used by *commhand_mock( )* to select the correct behavior
 
<u>Values:</u>\
__CMD_UNKNOWN__: the input did not match any known command (*0*)\
__CMD_NONE__: no command was given (*1*)\
__CMD_RUN__: start a wheel on a given axis in a given direction (*2*)\
__CMD_STOP__: stop one axis or every axis (*3*)\
__CMD_HELP__: print the help text (*4*)\
__CMD_SET__: set the system mode (*5*)
 
<u>Implementation:</u>\
Declared with a fixed underlying type of *uint8_t*, so each value of the enum is stored in 8 bits instead of the 32 bits a normal enum would use, a 75% decrease. Since a *uint8_t* holds *0* to *255*, there is plenty of room to add more commands. The *<cstdint>* header is included to provide *uint8_t*
 
<u>Notes:</u>\
*CMD_UNKNOWN* is the value *parse_command( )* starts with and is the value returned by *find_command( )* when there is no match. *CMD_NONE* is not in the command table, so it is never produced by the parser. The size of *command_t* is checked by a *static_assert* in *Comhand.h*, which relies on this enum being 1 byte. Arguments are subject to change throughout development.
 
&nbsp;
 
#### argument_id
 
```cpp
enum argument_id : uint8_t
```
 
<u>Function:</u>\
Used to identify the arguments parsed from the raw command string. Stored in the *args* array of the *command_t* struct and used by *commhand_mock( )* to select the axis, direction, or mode of a command
 
<u>Values:</u>\
__ARG_UNKNOWN__: the argument did not match any known argument (*0*)\
__ARG_NONE__: no argument was given (*1*)\
__ARG_X__: the X axis, pitch (*2*)\
__ARG_Y__: the Y axis, roll (*3*)\
__ARG_Z__: the Z axis, yaw (*4*)\
__ARG_CC__: counter-clockwise direction (*5*)\
__ARG_CW__: clockwise direction (*6*)\
__ARG_SAFE__: the Safe mode (*7*)\
__ARG_STANDBY__: the Standby mode (*8*)\
__ARG_SCIENCE__: the Science mode, written as **Sci** in a command (*9*)
 
<u>Implementation:</u>\
Uses a *uint8_t* underlying type like *command_id*. The axis values (*ARG_X*, *ARG_Y*, *ARG_Z*) are used as the first argument of **RUN** and **STOP**, *ARG_CC* and *ARG_CW* are used as the second argument of **RUN**, which *commhand_mock( )* converts with *argToDirection( )*, and the mode values (*ARG_SAFE*, *ARG_STANDBY*, *ARG_SCIENCE*) are used as the argument of **SET**
 
<u>Notes:</u>\
*is_axis( )* checks for an axis using the range from *ARG_X* to *ARG_Z*, so those three values must stay next to each other and in that order. *ARG_NONE* is *1* and not *0*, so a zero-initialized argument is *ARG_UNKNOWN*. *parse_command( )* sets every unused argument slot to *ARG_NONE* itself, so that a missing argument can be told apart from an unrecognized one. Arguments are subject to change throughout development.

&nbsp;

### Radio.h

#### Pin and Radio Macros

```cpp
#define RFM69_CS, RFM69_G0, RFM69_RST, SCK, MISO, MOSI, RF69_FREQ, GST_ADDRESS, SAT_ADDRESS, MAX_ARGS
```

<u>Function:</u>\
Used to set the pin assignments, radio frequency, node addresses, and packet size limits for the RFM69 radio

<u>Values:</u>\
__RFM69_CS__: SPI chip select pin (*5*)\
__RFM69_G0__: interrupt pin of the radio (*2*)\
__RFM69_RST__: reset pin of the radio (*4*)\
__SCK__, __MISO__, __MOSI__: SPI bus pins (*18*, *19*, *23*)\
__RF69_FREQ__: radio frequency in MHz (*433.0*)\
__GST_ADDRESS__: network address of the ground station (*0x01*)\
__SAT_ADDRESS__: network address of the satellite (*0x02*)\
__MAX_ARGS__: the maximum number of arguments in a command packet (*2*)

<u>Implementation:</u>\
The numbers in the comments next to the pins are the alternate pins from a previous wiring. If the board is rewired, only these macros need to change

<u>Notes:</u>\
*SCK*, *MISO*, and *MOSI* are very common names and may collide with macros defined by the board package

&nbsp;

#### status_code

```cpp
enum status_code : uint8_t
```

<u>Function:</u>\
Used to report the result of executing a received command. Stored in the *status* field of the *resp_packet_t* struct and returned by *execute( )*

<u>Values:</u>\
__STATUS_OK__: the command was valid and executed (*0*)\
__STATUS_BAD_LEN__: the packet was not the expected length (*1*)\
__STATUS_BAD_CMD__: the command is not known (*2*)\
__STATUS_BAD_AXIS__: the axis argument is invalid (*3*)\
__STATUS_BAD_DIR__: the direction argument is invalid (*4*)\
__STATUS_BAD_MODE__: the LED mode argument is invalid (*5*)\
__STATUS_INTERNAL__: an internal error occurred (*6*)

<u>Implementation:</u>\
Uses a *uint8_t* underlying type like *command_id*, so a status fits in one byte of the response packet. Each value has matching text in *status_text( )*, so any new status must also be added there

<u>Notes:</u>\
*STATUS_BAD_LEN* and *STATUS_INTERNAL* are never returned by *execute( )*. The length check is expected to happen where the packet is received

&nbsp;

#### cmd_packet_t

```cpp
typedef struct { uint8_t seq; uint8_t cmd; uint8_t args[MAX_ARGS]; } cmd_packet_t
```

<u>Function:</u>\
The packet sent from the ground station to the satellite that carries one command

<u>Fields:</u>\
__seq__: sequence number used to match a command to its response\
__cmd__: the *command_id* of the command\
__args__: the *argument_id* values of the command (*MAX_ARGS* of them)

<u>Implementation:</u>\
Every field is a *uint8_t* so the struct has no padding and is 4 bytes with the current *MAX_ARGS*. A *static_assert* enforces this at compile time, and compilation fails if *MAX_ARGS* or the fields change in a way that adds padding

<u>Notes:</u>\
Because the enums are stored as *uint8_t* in the packet, they must be cast back to *command_id* and *argument_id* on the receiving end, which *execute( )* does

&nbsp;

#### resp_packet_t

```cpp
typedef struct { uint8_t type; uint8_t seq; uint8_t status; uint8_t result; } resp_packet_t
```

<u>Function:</u>\
The packet sent from the satellite back to the ground station as an acknowledgment of a command

<u>Fields:</u>\
__type__: the message type (commented as *MSG_RESPONSE*)\
__seq__: the sequence number of the command being answered\
__status__: a *status_code* value\
__result__: the value returned by the command handler

<u>Notes:</u>\
*MSG_RESPONSE* is not defined in any uploaded file yet. The *alert_packet_t* struct (type, code, value) is commented out and planned for alerting the ground station of satellite issues, such as battery percent

&nbsp;

#### status_text( )

```cpp
const char* status_text(uint8_t pack_stat)
```

<u>Function:</u>\
Used to convert a status code into a human readable string. Returns a pointer to a string literal

<u>Parameter:</u>\
__uint8_t *pack_stat*__: the *status_code* value to convert

<u>Implementation:</u>\
Uses a *switch* statement on *pack_stat* to return text such as `OK`, `unknown command`, or `invalid axis`. Any value without its own case returns `internal error`

<u>Notes:</u>\
The returned strings are literals, so they do not need to be freed

&nbsp;

#### set_up_SAT( )

```cpp
int set_up_SAT( void )
```

<u>Function:</u>\
Used to initialize the RFM69 radio for the satellite. Returns an *int* value based on success

<u>Parameter:</u>\
None

<u>Implementation:</u>\
Performs the same reset, initialization, frequency, transmit power, and encryption key steps as *set_up_GST( )*. Returns *0* if the radio fails to initialize and *1* on success

<u>Notes:</u>\
Unlike *set_up_GST( )*, this does not call *SPI.begin( )* with the custom pins, so SPI uses the board's default pins. If the satellite is wired to the pins in *Radio.h*, this will need to be added.

&nbsp;

#### build_packet( )

```cpp
bool build_packet(cmd_packet_t& pkt, uint8_t& seqNum, const command_t *cmd)
```

<u>Function:</u>\
Used to convert a parsed command into a packet that is ready to transmit. Returns *true* on success and *false* if no command was given

<u>Parameter:</u>\
__cmd_packet_t& *pkt*__: the packet to be filled in\
__uint8_t& *seqNum*__: the sequence counter, which is incremented for each packet built\
__const command_t **cmd*__: the command populated by *parse_command( )*

<u>Implementation:</u>\
Returns *false* if *cmd* is *nullptr*. Otherwise it stores *seqNum* in *pkt.seq* and then increments it, casts *cmd->cmd* into *pkt.cmd*, and copies the *MAX_ARGS* arguments into *pkt.args*

<u>Notes:</u>\
The *seqNum* parameter has the same name as the global *seqNum* and hides it. This works if the global is passed in, but is worth keeping in mind. The command is not checked for validity here, because *execute( )* does that on the satellite

&nbsp;

#### execute( )

```cpp
uint8_t execute(const cmd_packet_t& p, uint8_t& result)
```

<u>Function:</u>\
Used on the satellite to validate a received command packet and run it. Returns a *status_code*, and places the value from the command handler in *result*

<u>Parameter:</u>\
__const cmd_packet_t& *p*__: the received command packet\
__uint8_t& *result*__: filled with the value returned by the command handler on success

<u>Implementation:</u>\
Rebuilds a *command_t* from the packet by casting the bytes back to *command_id* and *argument_id*, then validates the arguments with a *switch* on the command:

&emsp;__CMD_RUN__\
&emsp;*args[0]* must be from *ARG_X* to *ARG_Z*, or *STATUS_BAD_AXIS* is returned. *args[1]* must be *ARG_CC*, *ARG_CW*, or *ARG_NONE*, or *STATUS_BAD_DIR* is returned

&emsp;__CMD_STOP__\
&emsp;*args[0]* must be *ARG_NONE* (stop all) or an axis, or *STATUS_BAD_AXIS* is returned

&emsp;__CMD_HELP__\
&emsp;No validation is needed

&emsp;__CMD_SET__\
&emsp;*args[0]* must be from *ARG_SAFE* to *ARG_SCIENCE*, or *STATUS_BAD_MODE* is returned

&emsp;__default__\
&emsp;Returns *STATUS_BAD_CMD*

If validation passes, the command is run with *commhand_mock( )*, its return value is stored in *result*, and *STATUS_OK* is returned

<u>Notes:</u>\
The range checks depend on the order of the *argument_id* enum, so reordering it will break them. *commhand_mock( )* is not described in the manual yet and will need to be replaced when the command set changes for Sprint 2. *CMD_RUN* accepts *ARG_NONE* as a direction, which should be confirmed as intended

### Led.h

#### Global Variables

```cpp
extern uint8_t NeoPixel_Pin
extern uint8_t num_leds
extern NeoPixel
extern uint32_t White
extern uint32_t Blue
extern uint32_t Gold
```

<u>Function:</u>\
Used to configure the NeoPixel LEDs on the satellite and set the colors used by the LED modes

<u>Values:</u>\
__NeoPixel_Pin__: the data pin of the LED strip (*13*)\
__num_leds__: the number of LEDs on the satellite (*6*)\
__NeoPixel__: the *Adafruit_NeoPixel* object (GRB order, 800 kHz) shared by all LED functions\
__White__: *(255, 255, 255)*\
__Blue__: navy blue, *(25, 45, 95)*\
__Gold__: gold, *(245, 170, 25)*

<u>Implementation:</u>\
Declared *extern* in *Led.h* and defined in *Led.cpp*. To change the number of LEDs or the pin, edit *num_leds* and *NeoPixel_Pin* at the top of *Led.cpp*


&nbsp;

#### led_setup( )

```cpp
void led_setup( void )
```

<u>Function:</u>\
Used to initialize the NeoPixel strip. Returns no value

<u>Parameter:</u>\
None

<u>Implementation:</u>\
Calls *NeoPixel.begin( )*, sets the brightness to the maximum (*255*), then clears the pixels and calls *show( )* so all LEDs start off. Must be called once in *setup( )* before any mode function is used

&nbsp;

#### led_Safe( )

```cpp
int led_Safe(int debug)
```

<u>Function:</u>\
Used to show the *Safe* LED mode, where a single white LED moves along the strip. Returns *6*

<u>Parameter:</u>\
__int *debug*__: if *1*, prints `In Safe mode` to the serial port

<u>Implementation:</u>\
Loops through each LED. Each time it clears the strip, turns on only LED *i* in white, and waits 500 ms. When finished it clears the strip

<u>Notes:</u>\
This is blocking and takes *num_leds* times 500 ms (3 seconds). The return value is a placeholder ID

&nbsp;

#### led_Standby( )

```cpp
int led_Standby(int debug)
```

<u>Function:</u>\
Used to show the *Standby* LED mode, where every LED is solid blue. Returns *7*

<u>Parameter:</u>\
__int *debug*__: if *1*, prints `In StandBy mode` to the serial port

<u>Implementation:</u>\
Fills all LEDs with *Blue*, shows them for 3 seconds, then clears the strip

<u>Notes:</u>\
This is blocking for 3 seconds. The return value is a placeholder ID

&nbsp;

#### led_Science( )

```cpp
int led_Science(int debug)
```

<u>Function:</u>\
Used to show the *Science* LED mode, where every LED is gold and then dims. Returns *8*

<u>Parameter:</u>\
__int *debug*__: if *1*, prints `In Science mode` to the serial port

<u>Implementation:</u>\
Sets full brightness and fills all LEDs with *Gold* for 3 seconds. It then lowers the brightness to *80* for 3 seconds, restores the brightness to *255*, and clears the strip

<u>Notes:</u>\
This is blocking for 6 seconds, so the radio cannot be serviced during it. The return value is a placeholder ID

&nbsp;

#### set_mode( )

```cpp
int set_mode(uint8_t mode)
```

<u>Function:</u>\
Used to select and run an LED mode from an *argument_id*. Returns the value of the mode function that ran

<u>Parameter:</u>\
__uint8_t *mode*__: *ARG_SAFE*, *ARG_STANDBY*, or *ARG_SCIENCE*

<u>Implementation:</u>\
Sets a local *debug* variable to *1* so serial messages are always printed, then uses a *switch* on *mode* to call *led_Safe( )*, *led_Standby( )*, or *led_Science( )* and returns the result. Called when a *CMD_SET* command is handled


### Attitude.h

#### axis_of_three

```cpp
extern const char* axis_of_three[]
```

<u>Function:</u>\
Used to convert an axis to its name for serial output

<u>Values:</u>\
Index *0* is `"X"`, *1* is `"Y"`, and *2* is `"Z"`

<u>Implementation:</u>\
Defined in *Attitude.cpp*. Because *ARG_X* to *ARG_Z* have the values *2* to *4*, the code indexes it with *axis - 2*

<u>Notes:</u>\
There is no bounds check, so an axis outside *ARG_X* to *ARG_Z* reads outside the array. Axes should be validated first, as *execute( )* does

&nbsp;

#### direction

```cpp
typedef enum { CC, CW } direction
```

<u>Function:</u>\
Used to identify the direction of the current through a wheel or magnetorquer

<u>Values:</u>\
__CC__: counter-clockwise (*0*)\
__CW__: clockwise (*1*)

<u>Implementation:</u>\
This is a normal *int* sized enum, unlike the *uint8_t* enums in *Types.h*. It is separate from *ARG_CC* and *ARG_CW*, so one must be converted into the other, which *argToDirection( )* does in *commhand( )*

&nbsp;

#### run_wheel_mock( )

```cpp
int run_wheel_mock(int axis, direction dir)
```

<u>Function:</u>\
Mock of running attitude control in one axis and direction. Prints the action and returns an *int*

<u>Parameter:</u>\
__int *axis*__: the axis as an *argument_id* value (*ARG_X* to *ARG_Z*)\
__direction *dir*__: *CC* or *CW*

<u>Implementation:</u>\
Prints `running: ` followed by the axis name and direction to the serial port. Any value other than *CC* is printed as *CW*. Returns *axis - 2*, which is *0*, *1*, or *2* for X, Y, or Z, intended as a value to map to the LEDs

<u>Notes:</u>\
Mock function to be replaced with the real implementation for Sprint 2. No hardware is driven. The axis is not bounds checked

&nbsp;

#### stop_mock( )

```cpp
int stop_mock(int axis)
```

<u>Function:</u>\
Mock of stopping attitude control in one axis. Returns *3*

<u>Parameter:</u>\
__int *axis*__: the axis as an *argument_id* value (*ARG_X* to *ARG_Z*)

<u>Implementation:</u>\
Prints `stopping: ` followed by the axis name to the serial port, then returns the placeholder value *3*

<u>Notes:</u>\
The return value is a placeholder until the real hardware can be tested in the lab. The axis is not bounds checked

&nbsp;

#### stop_all_mock( )

```cpp
int stop_all_mock(void)
```

<u>Function:</u>\
Mock of stopping attitude control in every axis. Returns *4*

<u>Parameter:</u>\
None

<u>Implementation:</u>\
Prints `stopping all` to the serial port, then returns the placeholder value *4*

<u>Notes:</u>\
This uses *Serial.print* instead of *Serial.println*, so the next serial message continues on the same line. The return value is a placeholder, and the function is expected to be replaced for Sprint 2

### Power.h

#### set_up_INA219( )

```cpp
int set_up_INA219( void )
```

<u>Function:</u>\
Used to initialize the I2C bus and the INA219 current/voltage sensor so that measurements can be taken. Returns an *int* value based on success

<u>Parameter:</u>\
None

<u>Implementation:</u>\
Starts the I2C bus with *Wire.begin( )* using the *SDA_Pin* and *SCL_Pin* pins, sets the battery charge tracker *q_capacity* to the maximum capacity *q_max*, and records the starting time in *last_time* using *millis( )*. It then calls *ina219.begin( )* to connect to the sensor. If the sensor is not found, prints `Failed to find INA219 chip` to the serial port and returns *0*. On success, prints a status message and returns *1*

<u>Notes:</u>\
The return values are a placeholder until proper error handling is implemented. The blocking *while* loop from the example code is commented out so a missing sensor does not halt the program. The initialization of *q_capacity* and *last_time* is intended for Sprint 1 only, until interrupts can be worked out for the satellite. The sensor setup was copied from an example and will be changed to better fit the needs of the project

&nbsp;

#### take_measurment( )

```cpp
void take_measurment( int flag)
```

<u>Function:</u>\
Used to read the current sensor values from the INA219 and store them in the library's global variables. Optionally prints the readings to the serial port. Returns no value

<u>Parameter:</u>\
__int *flag*__: an int that controls printing. If *1*, the readings are printed to the serial port. Any other value takes the measurements without printing

<u>Implementation:</u>\
Reads the shunt voltage (mV), bus voltage (V), current (mA), and power (mW) from the INA219 and stores them in *shuntvoltage*, *busvoltage*, *current_mA*, and *power_mW*. The load voltage is then calculated as *busvoltage* plus *shuntvoltage* converted from mV to V, and stored in *loadvoltage*. If *flag* is *1*, all five values are printed with their units

<u>Notes:</u>\
Printing is optional because a *Serial* print inside an interrupt will crash the program. This allows the function to be called safely from an interrupt if interrupts are implemented later. The function name contains a spelling error (*measurment*) and should be corrected if renamed

&nbsp;

#### get_curr_SoC( )

```cpp
float get_curr_SoC( void )
```

<u>Function:</u>\
Used to estimate the battery's current state of charge (SoC) by tracking the remaining charge in mAh. Returns a *float* value between *0.0* and *1.0*

<u>Parameter:</u>\
None

<u>Implementation:</u>\
Calls *take_measurment( )* with a flag of *0* to update the sensor values without printing. The time elapsed since the last call is calculated in milliseconds (*dt_ms*) and *last_time* is updated. The charge used is calculated as *current_mA* multiplied by *dt_ms* divided by *3,600,000* to convert mA·ms to mAh, and is subtracted from *q_capacity*. *q_capacity* is then clamped between *0* and *q_max*, and *SoC* is calculated as *q_capacity* divided by *q_max*

<u>Notes:</u>\
This function was generated with AI assistant. The unsigned subtraction used to find *dt_ms* handles *millis( )* rollover correctly. Unlike *get_curr_SoC( )*, this function stores the remaining charge in *q_capacity* itself rather than reducing *SoC* directly, so the units stay consistent, needs further testing to determine completion. 

### Logger.h

#### Important Note:

The Logger source code files are not used in the Satellite as of this moment. Can be used for logging errors, alerts, and other messages to be sent to the Ground Staion.

[1]:https://www.w3schools.com/c/
[2]:https://www.w3schools.com/cpp/
[3]:https://github.com/evanharbison02/Group-3-Small-Satellite-Repository-/wiki/Repository-Conduct-Guide#pre-commit-check
[4]:https://github.com/evanharbison02/Group-3-Small-Satellite-Repository-/wiki/Repository-Conduct-Guide
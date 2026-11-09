# Ground Station System Programmer's Manual
This manual documents the functions, data types, and interfaces in the ground station system's source code. It is meant to help future programmers understand, modify, and extend the system by explaining how the code is designed and implemented 

## Command Structure and Mapping

Commands are covered in more detail in the Ground Station's source libraries section. Before then, it helps to understand how commands are structured and mapped, especially if you ever need to create a new one. Knowing these rules will help you build commands that match both the user experience and the source code logic.

Every command has two parts:

- **Command name**: the action the satellite should take
- **Command arguments**: the details that modify that action

### Command Names

A command name is the action you want the satellite to perform.

Examples:

- "Go to..."
- "Walk the..."
- "Talk with..."

### Command Arguments

Arguments modify or give detail to the action. A command can take **no arguments or up to two**, which is the limit in our Ground Station.

Examples:

- "Go to the **_beach_**" (one argument)
- "Walk the **_dog_**" (one argument)
- "Talk with your **_brother_** and **_sister_**" (two arguments)
- "Go" (no arguments)

### Real-World Example

Take the instruction: "**_Go to_** the **_store_** and get **_milk_**."

- Command name: **_Go to_**
- Argument 1: **_store_**
- Argument 2: **_milk_**

Each of these parts is called a **token**. Using these tokens, the command for the Ground Station would look like this:

```
Go2 store milk
```

## Source Libraries

### Comhand.h 

#### parse_command( )

&emsp;_int parse_command( const char __*input__, command_t __cmd__)_

<u>Function:</u>\
Used to tokenize and parse a raw command string to a pointer to the correct *command_t* struct. Returns a *int* value based on success 

<u>Parameter:</u>\
__const char **input*__: a char sting pointer that represents the raw command sting read\
__command_t *cmd*__: a "blank" command_t struct to be populated with the paresed data
 
<u>Implementation:</u>\
Used to populate a *command_t* struct pointer to be used by the command handling fucntion. Preforms lexical and syntax analyze with the assistance from helper functions and data types with in the library's code 

&nbsp;

#### commhand( )

&emsp;_void commhand( command_t __*c__)_

<u>Function:</u>\
Used to execute a parsed command by dispatching on the command type stored in the *command_t* struct. Handles the *run*, *stop*, and *help* commands, and does nothing for any unrecognized command. Returns no value

<u>Parameter:</u>\
__command_t *c*__: a pointer to a *command_t* struct that has already been populated by *parse_command( )*, holding the command type (*cmd*) and up to two arguments (*arg1*, *arg2*)

<u>Implementation:</u>\
Uses a *switch* statement on *c->cmd* to select the correct behavior. Errors are reported over the serial port and the function exits early without changing any hardware state

&emsp;__CMD_RUN__\
&emsp;Validates that *arg1* is a nonzero axis value, then looks up the matching *Magnetorquer* with *findMag( )*. If the axis is invalid, prints `ERROR: invalid axis`. If no magnetorquer is found, prints `ERROR: mag not found`. On success, starts the magnetorquer with *begin( )* and sets its torque direction by converting *arg2* with *argToDirection( )*

&emsp;__CMD_STOP__\
&emsp;If *arg1* is *ARG_UNKNOWN*, stops every magnetorquer by calling *stop_all_mock( )*. Otherwise, validates *arg1* and looks up the magnetorquer using the same checks and error messages as *CMD_RUN*, then stops that single axis with *stop_mock( )*

&emsp;__CMD_HELP__\
&emsp;Prints the help text (*helpTxt*) to the serial port

&emsp;__default__\
&emsp;Unrecognized commands are ignored

<u>Notes:</u>\
__(Fall 2026 Update)__ This function will need to be changed for Sprint 2 and will not work as written. *stop_mock( )* and *stop_all_mock( )* are mock functions and should be replaced with real implementations. In *CMD_STOP*, the single-axis branch uses *return* with the result of *stop_mock( )* in a *void* function, while the other branches use *break*. This should be made consistent. Understand that commands will change to meet the requirments of this current Sprint 

### Logger.h  

### Types.h

#### command_id

&emsp;_enum command_id : uint8_t_

<u>Function:</u>\
Used to identify which command was parsed from the raw command string. Stored in the *cmd* field of the *command_t* struct and used by *commhand( )* to select the correct behavior

<u>Values:</u>\
__CMD_UNKNOWN__: the input did not match any known command (*0*)\
__CMD_NONE__: no command was given (*1*)\
__CMD_RUN__: start a magnetorquer (*2*)\
__CMD_STOP__: stop one or all magnetorquers (*3*)\
__CMD_HELP__: print the help text (*4*)

<u>Implementation:</u>\
Declared with a fixed underlying type of *uint8_t*, so each value of the enum is stored in 8 bits instead of the 32 bits a normal enum would use, a 75% decrease. Since a *uint8_t* holds *0* to *255*, there is plenty of room to add more commands

<u>Notes:</u>\
The commands will be changed for Sprint 2

&nbsp;

#### armumnet_id

&emsp;_enum armumnet_id : uint8_t_

<u>Function:</u>\
Used to identify the argument parsed from the raw command string. Stored in the *arg1* and *arg2* fields of the *command_t* struct and used by *commhand( )* to select the axis or direction of a command

<u>Values:</u>\
__ARG_UNKNOWN__: the argument did not match any known argument (*0*)\
__ARG_NONE__: no argument was given (*1*)\
__ARG_ACORE__: selects the *ACORE* magnetorquer (*2*)\
__ARG_SCORE1__: selects the *SCORE1* magnetorquer (*3*)\
__ARG_SCORE2__: selects the *SCORE2* magnetorquer (*4*)\
__ARG_CC__: counter-clockwise direction (*5*)\
__ARG_CW__: clockwise direction (*6*)

<u>Implementation:</u>\
Uses a *uint8_t* underlying type like *command_id*. The first three named values are used as the axis argument (*arg1*) and *ARG_CC* and *ARG_CW* are used as the direction argument (*arg2*), which *commhand( )* converts with *argToDirection( )*

<u>Notes:</u>\
The arguments will be changed for Sprint 2. The enum name contains a spelling error (*armumnet*) and should be corrected to *argument_id* if renamed. *ARG_UNKNOWN* has the value *0*, so a check such as *!c->arg1* in *commhand( )* is also true for *ARG_UNKNOWN*, which is worth keeping in mind. There is also a trailing comma after *ARG_CW*, which is legal in C++ but inconsistent with the other enums

&nbsp;

#### error_id

&emsp;_enum error_id : uint8_t_

<u>Function:</u>\
Used to identify the type of an error that has occurred

<u>Values:</u>\
__ERR_UNKNOWN__: the error type could not be determined (*0*)\
__ERR_LOGIC__: an error in the program's logic (*1*)\
__ERR_INPUT__: an error caused by invalid input (*2*)\
__ERR_COUNT__: the total number of error types, not a real error (*3*)

<u>Implementation:</u>\
Uses a *uint8_t* underlying type like *command_id*. *ERR_COUNT* is always the last value, so it automatically equals the number of error types and can be used to size lookup tables or bound loops. New error types must be added before it

<u>Notes:</u>\

&nbsp;

#### origin_id

&emsp;_enum origin_id : uint8_t_

<u>Function:</u>\
Used to identify which file or module an error originated from

<u>Values:</u>\
__ORIG_UNKNOWN__: the origin could not be determined (*0*)\
__ORIG_COMMHAND__: the command handling code (*1*)\
__ORIG_LOGGER__: the logger (*2*)\
__ORIG_POWER__: the power monitoring code (*3*)\
__ORIG_COUNT__: the total number of origins, not a real origin (*4*)

<u>Implementation:</u>\
Uses a *uint8_t* underlying type like *command_id*. *ORIG_COUNT* is always the last value and equals the number of origins. New origins must be added before it

<u>Notes:</u>\
More files will be added later on, so this enum is expected to grow

&nbsp;

#### message_id

&emsp;_enum message_id : uint8_t_

<u>Function:</u>\
Used to identify the message that is mapped to a respective error

<u>Values:</u>\
__MESS_UNKNOWN__: the message could not be determined (*0*)\
__MESS_PLACEHOLDER__: a placeholder message until real messages are written (*1*)\
__MESS_CONT__: the total number of messages, not a real message (*2*)

<u>Implementation:</u>\
Uses a *uint8_t* underlying type like *command_id*. *MESS_CONT* is always the last value and equals the number of messages. New messages must be added before it

<u>Notes:</u>\
*MESS_CONT* is likely meant to be *MESS_COUNT* to match *ERR_COUNT* and *ORIG_COUNT*, and should be corrected if renamed. *MESS_PLACEHOLDER* should be replaced once proper error handling is implemented

### Radio.h

### Led.h

### Logger.h

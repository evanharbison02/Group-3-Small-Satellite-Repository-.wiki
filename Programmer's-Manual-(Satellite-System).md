# Satellite System Programmer's Manual
This manual documents the functions, data types, and interfaces in the satellite system's source code. It is meant to help future programmers understand, modify, and extend the system by explaining how the code is designed and implemented.

The manual is split into two sections:

- **Satellite System source code**
- **Ground Station System source code**

Each serves a different function in the mission, so each uses its own functions, data types, interfaces, algorithms, and logic. Any differences between the two are noted in the relevant section.

## Source Libraries 

### Comhand.h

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

### Power.h

#### set_up_INA219( )

&emsp;_int set_up_INA219( void )_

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

&emsp;_void take_measurment( int __flag__)_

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

&emsp;_float get_curr_SoC( void )_

<u>Function:</u>\
Used to estimate the battery's current state of charge (SoC) using current measurements over time. Returns a *float* value between *0.0* and *1.0*

<u>Parameter:</u>\
None

<u>Implementation:</u>\
Calls *take_measurment( )* with a flag of *0* to update the sensor values without printing, then copies *current_mA* into a local variable *i*. The time elapsed since the last call is calculated from *millis( )* and stored in *DT_S*, and *last_time* is updated. The *SoC* is reduced by the charge used (*i* multiplied by *DT_S*) divided by *q_capacity*. The result is clamped so that the returned value stays within *0.0* and *1.0*

<u>Notes:</u>\
This function needs rework. *DT_S* is named as seconds but is calculated in milliseconds, so the units of the charge calculation do not match *q_capacity*. The local copy *i* may not be needed, but is kept to preserve the original *current_mA* value. This function is replaced by *get_curr_SoC2( )*

&nbsp;

#### get_curr_SoC2( )

&emsp;_float get_curr_SoC2( void )_

<u>Function:</u>\
Used to estimate the battery's current state of charge (SoC) by tracking the remaining charge in mAh. Returns a *float* value between *0.0* and *1.0*

<u>Parameter:</u>\
None

<u>Implementation:</u>\
Calls *take_measurment( )* with a flag of *0* to update the sensor values without printing. The time elapsed since the last call is calculated in milliseconds (*dt_ms*) and *last_time* is updated. The charge used is calculated as *current_mA* multiplied by *dt_ms* divided by *3,600,000* to convert mA·ms to mAh, and is subtracted from *q_capacity*. *q_capacity* is then clamped between *0* and *q_max*, and *SoC* is calculated as *q_capacity* divided by *q_max*

<u>Notes:</u>\
This function was generated by an AI assistant. The unsigned subtraction used to find *dt_ms* handles *millis( )* rollover correctly. Unlike *get_curr_SoC( )*, this function stores the remaining charge in *q_capacity* itself rather than reducing *SoC* directly, so the units stay consistent, needs further testing to determine completion. 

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
 

## Ground Station System
Although it is a sub-system of the CubeSat design, its source code is structured differently enough that it should be treated as a separate embedded device.


  
<img width="201" height="180" alt="Zenith Icon Color" src="https://github.com/user-attachments/assets/027295bb-7bc3-446a-9e22-6ef83ec5c114" />

# User Manual

## Getting The System Running

1. Open Arduino IDE and open the Ground station sketch 
2. Insure the correct libraries are installed, if not insure the following libraries are installed 
    - RadioHead
    - Adafruit INA219
    - Adafruit NeoPixel
    - Adafruit BusIO
    - Adafruit GFX Library 
    - Adafruit SSD 1306
    - ESP32TimerInterrupt
    - **Note:** Libraries are subject to change as project develops
3. Connect the ESP32 to your computer and insure that the correct board is selected (ESP32 Dev Module)
4. Once the ESP32 is connected, select the option to upload to the ESP
    - **Important:** You will need to be in boot mode when you upload 
        1. hold down the button labled **BOOT** while uploading 
        2. you will know you have succesfully uploaded if no error occurs 
5. After the system code has been uploaded to the ESP32 then select the option labeled "Start Debugging"
6. In debugging mode go to serial monitor and make sure it matches the baud rate set in the setup fucntion in your main .ino file 
7. Lastly press the butten labled **EN** on the board and you may begin testing

## Commands

Commands are how you tell the satellite what to do. Each command has two parts:

- **Name**: the action to perform
- **Arguments**: the details of that action (none, one, or two)

### Examples

| Everyday phrase | Name | Arguments |
|---|---|---|
| "Go" | Go | none |
| "Walk the **dog**" | Walk the | dog |
| "Go to the **store** and **get milk**" | Go to | store, get milk |

### Entering a Command

Commands are entered in the serial monitor and are read by the ground station once you press enter

Type the command name, followed by its arguments, separated by spaces, and press enter

#### List of Commands 
| Command Name | Arguments | Description | Example |
|---|---|---|---|
| Help | none | prints out the lsit of commands, arguments, and a short dercription of each command | `Help` |
| Set | Safe, Standby, Sci | Will allow the user to select the LED display options depending on selected argument | `Set Standby` |
| Run | X, Y, Z, CC, CW | Will allow the user to control the attitude of the Satalite. Command will include an axis followed by a direction | `Run Y CW` |  
| Stop | none | Will stop the attitude control subsystem from running | `Stop` |

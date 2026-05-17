# Blinky (Bare Metal)
This is a minimal bare metal implementation of blinking an LED every second using GPIO and a general purpose timer (TIM2) on an STM32F411CEUx board.



https://github.com/user-attachments/assets/0744de4d-591e-4740-9000-a83b4bca5354



## Building
To build this project, ensure you have the ARM toolchain `arm-none-eabi-gcc` to compile. Then, from project root:
1. `mkdir build` (stay in root)
2. `cmake -B build -DCMAKE_TOOLCHAIN_FILE=cubeide-gcc.cmake` (include `-DCMAKE_BUILD_TYPE=Debug` if you plan on debugging)
3. `cmake --build build` (from root)

This will generate a `blinky-bare-metal.elf` file in `build/` to flash on your MCU.

Load up STM32CubeProgrammer (or whatever you use) and flash the board!

## Wiring
An LED is wired to GPIO pin PA5. Resistor connects the cathode to ground from MCU. That's pretty much it.

## How it Works
By default, the STM32F411CEUx runs an internal clock of 16MHz. This will be important on configuring the clock time correctly.

### Peripheral Setup
We need to enable peripherals on two busses. GPIO is on AHB1 bus and timers are on APB1 bus.

#### LED
For the LED, we enable GPIO port A and configure it as output mode to write signals. On startup, we will write a high signal to the output data register (ODR) for pin 5.

#### Timer
The timer involves more setup. Firstly, we need to do some calculations to get a one second timer.

Our internal clock is 16Mhz. We use the prescaler (PSC) to divide by 16000 to bring that to 16MHz / 16000 = 1000Hz which is equivalent to one millisecond (1ms)

Then we set the auto-reload register (ARR) to 1000 ticks which gives us 1ms * 1000 = 1s, our desired interval.

After setting the prescaler and auto-reload registers, we initialze the timer with the event generation register (EGR).

After that, we clear the TIM2 interrupt flag from the status register (SR) (just to make sure it's clear) and enable the TIM2 timer using the first control register (CR1).

### Blinking the LED
In the main event loop, we wait until the interrupt flag is set in the timer's status register (SR). Once that bit is set (timer completed cycle), we toggle the GPIO pin by XORing the ODR register for that pin and (importantly) clear the interrupt flag on the timer's status register (otherwise the timer would never reset.)

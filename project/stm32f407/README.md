### 1. Chip

#### 1.1 Chip Info

Chip Name: STM32F407ZGT6.

Extern Oscillator: 8MHz.

UART Pin: TX/RX PA9/PA10.

IIC Pin: SCL/SDA PB8/PB9.

### 2. Development and Debugging

#### 2.1 Integrated Development Environment

LibDriver provides both Keil and IAR integrated development environment projects.

MDK is the Keil ARM project and your Keil version must be 5 or higher.Keil ARM project needs STMicroelectronics STM32F4 Series Device Family Pack and you can download from https://www.keil.com/dd2/stmicroelectronics/stm32f407zgtx.

EW is the IAR ARM project and your IAR version must be 9 or higher.

#### 2.2 Serial Port Parameter

Baud Rate: 115200.

Data Bits : 8.

Stop Bits: 1.

Parity: None.

Flow Control: None.

#### 2.3 Serial Port Assistant

We use '\n' to wrap lines.If your serial port assistant displays exceptions (e.g. the displayed content does not divide lines), please modify the configuration of your serial port assistant or replace one that supports '\n' parsing.

### 3. AHT25

#### 3.1 Command Instruction

1. Show aht25 chip and driver information.

   ```shell
   aht25 (-i | --information)
   ```

2. Show aht25 help.

   ```shell
   aht25 (-h | --help)
   ```

3. Show aht25 pin connections of the current board.

   ```shell
   aht25 (-p | --port)
   ```

4. Run aht25 read test, num means test times.

   ```shell
   aht25 (-t read | --test=read) [--times=<num>]
   ```

5. Run aht25 read function, num means test times.

   ```shell
   aht25 (-e read | --example=read) [--times=<num>]
   ```

#### 3.2 Command Example

```shell
aht25 -i

aht25: chip is ASAIR AHT25.
aht25: manufacturer is ASAIR.
aht25: interface is IIC.
aht25: driver version is 1.0.
aht25: min supply voltage is 2.2V.
aht25: max supply voltage is 5.5V.
aht25: max current is 0.98mA.
aht25: max temperature is 80.0C.
aht25: min temperature is -40.0C.
```

```shell
aht25 -p

aht25: SCL connected to GPIOB PIN8.
aht25: SDA connected to GPIOB PIN9.
```

```shell
aht25 -t read --times=3

aht25: chip is ASAIR AHT25.
aht25: manufacturer is ASAIR.
aht25: interface is IIC.
aht25: driver version is 1.0.
aht25: min supply voltage is 2.2V.
aht25: max supply voltage is 5.5V.
aht25: max current is 0.98mA.
aht25: max temperature is 80.0C.
aht25: min temperature is -40.0C.
aht25: start read test.
aht25: temperature: 30.0C.
aht25: humidity: 26%.
aht25: temperature: 29.9C.
aht25: humidity: 26%.
aht25: temperature: 29.7C.
aht25: humidity: 26%.
aht25: finish read test.
```

```shell
aht25 -e read --times=3

aht25: 1/3.
aht25: temperature is 28.54C.
aht25: humidity is 26%.
aht25: 2/3.
aht25: temperature is 28.40C.
aht25: humidity is 26%.
aht25: 3/3.
aht25: temperature is 28.28C.
aht25: humidity is 26%.
```

```shell
aht25 -h

Usage:
  aht25 (-i | --information)
  aht25 (-h | --help)
  aht25 (-p | --port)
  aht25 (-t read | --test=read) [--times=<num>]
  aht25 (-e read | --example=read) [--times=<num>]

Options:
  -e <read>, --example=<read>    Run the driver example.
  -h, --help                     Show the help.
  -i, --information              Show the chip information.
  -p, --port                     Display the pin connections of the current board.
  -t <read>, --test=<read>       Run the driver test.
      --times=<num>              Set the running times.([default: 3])
```


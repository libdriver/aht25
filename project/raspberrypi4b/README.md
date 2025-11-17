### 1. Board

#### 1.1 Board Info

Board Name: Raspberry Pi 4B.

IIC Pin: SCL/SDA GPIO3/GPIO2.

### 2. Install

#### 2.1 Dependencies

Install the necessary dependencies.

```shell
sudo apt-get install libgpiod-dev pkg-config cmake -y
```

#### 2.2 Makefile

Build the project.

```shell
make
```

Install the project and this is optional.

```shell
sudo make install
```

Uninstall the project and this is optional.

```shell
sudo make uninstall
```

#### 2.3 CMake

Build the project.

```shell
mkdir build && cd build 
cmake .. 
make
```

Install the project and this is optional.

```shell
sudo make install
```

Uninstall the project and this is optional.

```shell
sudo make uninstall
```

Test the project and this is optional.

```shell
make test
```

Find the compiled library in CMake. 

```cmake
find_package(aht25 REQUIRED)
```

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
./aht25 -i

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
./aht25 -p

aht25: SCL connected to GPIO3(BCM).
aht25: SDA connected to GPIO2(BCM).
```

```shell
./aht25 -t read --times=3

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
aht25: temperature: 33.8C.
aht25: humidity: 74%.
aht25: temperature: 33.8C.
aht25: humidity: 73%.
aht25: temperature: 33.7C.
aht25: humidity: 72%.
aht25: finish read test.
```

```shell
./aht25 -e read --times=3

aht25: 1/3.
aht25: temperature is 33.03C.
aht25: humidity is 65%.
aht25: 2/3.
aht25: temperature is 33.36C.
aht25: humidity is 66%.
aht25: 3/3.
aht25: temperature is 33.35C.
aht25: humidity is 67%.
```

```shell
./aht25 -h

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


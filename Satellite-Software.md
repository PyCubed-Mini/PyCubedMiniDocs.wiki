# Satellite Software

#
## Running Basic BeepSat Code on PyCubedMini Boards
- Our version of the BeepSat Code can be found [here](https://github.com/PyCubed-Mini/software_example_beepsat).
- The original PyCubed Beep-Sat Basic Guide can be found [here](https://pycubed.org/Beep-Sat-basic-a3074e1925d74835bd3e2e3543819981#65b0825774b24724b56933ab7703cf72).
#### Troubleshooting
- Can't read from the IMU: As suggested try changing the address from `0x69` to `0x68` in line 131 of `lib/pycubedmini.py`
- `self.IMU = bmx160.BMX160_I2C(self.i2c1,address=0x69)`

#
## Running Advanced BeepSat Code on PyCubedMini Boards
- Our version of the Advanced BeepSat Code can be found [here](https://github.com/PyCubed-Mini/software_example_beepsat/tree/main/advanced).
- The original PyCubed BeepSat Advanced Guide can be found [here](https://pycubed.org/Beep-Sat-advanced-2d93fbe63d1a42cc8ce084b6f19535ba).
#### Troubleshooting
- Can't read from the IMU: As suggested try changing the address from `0x69` to `0x68` in line 131 of `lib/pycubedmini.py`
- `self.IMU = bmx160.BMX160_I2C(self.i2c1,address=0x69)`

#
## Running the Radio Test on a PyCubedMini and Radio Board
- Copy the contents of [this folder](https://github.com/PyCubed-Mini/Tests/tree/main/radio-test) into the mainboard drive.
- Copy the contents of [this folder](pending upload) into the radio board drive.
- Execute the main files on both boards.

#
## Running the IMU Test on a PyCubedMini Board
- Copy the contents of [this folder](https://github.com/PyCubed-Mini/Tests/tree/main/imu_test) into the mainboard drive.
- Execute the main file.

#
## Running Basic Hardware Tests
- Copy the contents of [this folder](https://github.com/PyCubed-Mini/Tests/tree/main/hardware_tests) into the mainboard/flatsat drive. 
- Execute the main file.
# Satellite Software

## Troubleshooting
* Can't read from the IMU:
As suggested try changing the address from `0x69` to `0x68` in line 131 of `lib/pycubedmini.py`

`self.IMU = bmx160.BMX160_I2C(self.i2c1,address=0x69)`

# Running Basic BeepSat Code on PyCubedMini Boards
- Our version of the BeepSat Code can be found [here](https://github.com/PyCubed-Mini/software_example_beepsat).
- The original PyCubed Beep-Sat Basic Guide can be found [here](https://pycubed.org/Beep-Sat-basic-a3074e1925d74835bd3e2e3543819981#65b0825774b24724b56933ab7703cf72).

# Running Advanced BeepSat Code on PyCubedMini Boards
As of 04/11/2022 the Advanced BeepSat Code has not been modified to run on a PycubedMini board.
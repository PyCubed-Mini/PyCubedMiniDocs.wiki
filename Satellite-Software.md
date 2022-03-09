# Satellite Software

## Troubleshooting
* Can't read from the IMU:
As suggested try changing the address from `0x69` to `0x68` in line 131 of `lib/pycubedmini.py`

`self.IMU = bmx160.BMX160_I2C(self.i2c1,address=0x69)`
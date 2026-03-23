sensor notes from [github project](https://github.com/orgs/coffee-and-telesense/projects/2?pane=issue&itemId=93191941):

| Sensor | I<sup>2</sup>C Address | Data Points | PlatformIO Library Header | Meshtastic `#define` constant |
| :----: | :--------------------: | :---------: | :---------: | :---------: |
| BMP085 | 0x76, 0x77 | Temperature and barometric pressure | | |
| BMP180 | 0x76, 0x77 | Temperature and barometric pressure | | |
| BMP280 | 0x76, 0x77 | Temperature and barometric pressure | | |
| BME280 | 0x76, 0x77 | Temperature, barometric pressure and humidity | | |
| BME68x | 0x76, 0x77 | Temperature, barometric pressure, humidity and air resistance | | |
| MCP9808 | 0x18 | Temperature | | |
| INA260 | 0x40, 0x41, 0x43 | Current and Voltage | | |
| INA219 | 0x40, 0x41, 0x43 | Current and Voltage | | |
| INA3221 | 0x42 | 3-channel Current and Voltage | | |
| LPS22 | 0x5D, 0x5C | Barometric pressure | | |
| SHTC3 | 0x70 | Temperature and humidity | | |
| SHT31 | 0x44 | Temperature and humidity | | |
| PMSA003I | 0x12 | Concentration units by size and particle counts by size | | |
| DFROBOT_LARK | 0x42 | Temperature, barometric pressure, humidity, wind direction, wind speed | | |
| MAX30102 | 0x57 | Heart Rate, Oxygen Saturation, and body temperature | | |
| MLX90614 | 0x5A | Body temperature | | |
| SD4X | | CO2 | | |
| SD30 | 0x61 | Temperature, Humidity, and CO2 | | |
| DFRobot_RainfallSensor_I2C | 0x1d | Sensor working time, rainfall, X hour rainfall | | |

Specific I<sup>2</sup>C register addresses currently used by Meshtastic can be found [here](https://github.com/meshtastic/firmware/blob/4e8c4f0d558e8b9ed852f9fbb60fc5ab0c89864a/src/configuration.h#L103) with the exception of the SCD30 which has not be upstreamed yet.

Specific metrics supported by current Meshtastic protobufs can be found [here](https://github.com/meshtastic/protobufs/blob/master/meshtastic/telemetry.proto). Protobuf types can be converted to various programming languages, see the table I've made [here](https://github.com/orgs/coffee-and-telesense/projects/2/views/1?pane=issue&itemId=97024033)

Proposed sensors:
* ~~Rain Gauge~~ We have the expensive one that needs an I<sup>2</sup>C interface, and the DFRobot Rainfall Sensor is ordered
* Geophone/accelerometer for movement/seismic activity
* ~~Lightning sensor~~ We have one, but I forget its specific name and whether it has an I<sup>2</sup>C interface or not
* ~~Light sensor~~ We have one that does UV,IR, and Lux (visible spectrum): SparkFun Triad Spectroscopy Sensor (AS7265x)
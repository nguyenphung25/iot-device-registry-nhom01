# Mo hinh du lieu thiet bi

| Truong | Kieu | Y nghia |
|---|---|---|
| device_id | string | Ma dinh danh duy nhat cua thiet bi |
| name | string | Ten thiet bi |
| type | string | Loai thiet bi, vi du sensor, actuator hoac gateway |
| protocol | string | Giao thuc ket noi nhu Wi-Fi, BLE, LoRa hoac MQTT |
| location | string | Vi tri trien khai thiet bi |
| status | string | Trang thai active, inactive hoac maintenance |

## Vi du du lieu

| device_id | name | type | protocol | location | status |
|---|---|---|---|---|---|
| D01 | DHT11 | sensor | MQTT | Lab A | active |
| D02 | ESP32 Gateway | gateway | Wi-Fi | Lab A | active |
| D03 | PIR Motion Sensor | sensor | BLE | Lab B | inactive |
| D04 | Smart Relay | actuator | MQTT | Lab C | maintenance |

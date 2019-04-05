# Adding and Implementing New Sensors 

- Add the name of the new sensor to the `SensorType` [enum class](https://github.com/robotology-playground/wearables/blob/master/interfaces/IWear/include/Wearable/IWear/Sensors/ISensor.h#L39)
-  Add the sensor interface header file with all the member variables and methods inside the [Sensor](https://github.com/robotology-playground/wearables/tree/master/interfaces/IWear/include/Wearable/IWear/Sensors) directory. Take a look at [IVirtualLinkSensor](https://github.com/robotology-playground/wearables/blob/master/interfaces/IWear/include/Wearable/IWear/Sensors/IVirtualLinkKinSensor.h) to understand the interface implementation.
-  Add the interface header file of the new sensor to the [IWear.h](https://github.com/robotology-playground/wearables/blob/master/interfaces/IWear/include/Wearable/IWear/IWear.h) 
    -  Add [single sensor](https://github.com/robotology-playground/wearables/blob/04dd8b2a31aa30e7a2ed3e8e7e9532af0e463ccc/interfaces/IWear/include/Wearable/IWear/IWear.h#L91) virtual definition of the new sensor and update the [sensor utilities](https://github.com/robotology-playground/wearables/blob/04dd8b2a31aa30e7a2ed3e8e7e9532af0e463ccc/interfaces/IWear/include/Wearable/IWear/IWear.h#L150).
    - Add the [inline definitions](https://github.com/robotology-playground/wearables/blob/04dd8b2a31aa30e7a2ed3e8e7e9532af0e463ccc/interfaces/IWear/include/Wearable/IWear/IWear.h#L187) of the sensor interfaces following the same order as done for the other sensors. 

- Update the [WearableData.thrift](https://github.com/robotology-playground/wearables/blob/master/msgs/thrift/WearableData.thrift) file that contains the data structure of the wearable message streamed by the wearable devices. 
    - Add the new sensor data type  under [Sensor data types](https://github.com/robotology-playground/wearables/blob/04dd8b2a31aa30e7a2ed3e8e7e9532af0e463ccc/msgs/thrift/WearableData.thrift#L46). Make use of already available [Elementary Data Types](https://github.com/robotology-playground/wearables/blob/04dd8b2a31aa30e7a2ed3e8e7e9532af0e463ccc/msgs/thrift/WearableData.thrift#L23) to construct the new sensor data type. If the are not meeting your requirements, you can define new `data types`.
    - Add the new sensor data type under [WearData](https://github.com/robotology-playground/wearables/blob/04dd8b2a31aa30e7a2ed3e8e7e9532af0e463ccc/msgs/thrift/WearableData.thrift#L159) structure. 

- Implement the newly added sensor in [SensorImpl.h](https://github.com/robotology-playground/wearables/blob/master/impl/SensorsImpl/include/Wearable/IWear/Sensors/impl/SensorsImpl.h) and [SensorImpl.cpp](https://github.com/robotology-playground/wearables/blob/master/impl/SensorsImpl/SensorsImpl.cpp)

- Update the [IWearWrapper.cpp](https://github.com/robotology-playground/wearables/blob/master/wrappers/IWear/src/IWearWrapper.cpp) with the implementation of the new sensor.

- Update the [IWearRemapper.h](https://github.com/robotology-playground/wearables/blob/master/devices/IWearRemapper/include/IWearRemapper.h) with the virtual method overrided and implement the new sensor related data handling in [IWearRemapper.cpp](https://github.com/robotology-playground/wearables/blob/master/devices/IWearRemapper/src/IWearRemapper.cpp).

- Update all the currently available [wearable devices](https://github.com/robotology-playground/wearables/tree/master/devices) `header` and `cpp` files with the new sensor virtual methods overrider. Inside the `cpp` file return a `nullptr` if the device does not contain the new sensor.

- If the new sensor is present in a wearable device, implement all the sensor methods and handle the sensor information correctly. For example, check `VirtualJointKinSensor` [implementation](https://github.com/robotology-playground/wearables/commit/1857545b5c500dfac9a57355cb12894c366c516e) in `ICub` wearable device.

**NOTE:** After adding a new sensor and updating the [WearableData.thrift](https://github.com/robotology-playground/wearables/blob/master/msgs/thrift/WearableData.thrift) with the data of the new sensor, old data of wearable devices like `XsensSuit` that is saved without the updated `WearableData.thrift` file fail to work. This is because inside remapper, the call back methods on the wearable ports expects the new `WearableData` format.
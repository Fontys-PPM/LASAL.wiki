# Networks in General
There is only one big network. All networks that are created in the networks tab of the LASAL browser are only to better organise the instances. They all exist in the "master" network though. That also means that instances from different networks can be connected to each other. For this just right click a connection and click "Copy" and then "Paste Connection" on the instance you want to connect. In the following figure an example for the two possible types of connections. The line is a connection in the same network. The blue label is a connection that was copy / pasted from a different network.

<p align="center">
  <img src="./figures/network_connection_example.jpg" halign="center">
</p>

# Connection Data Types
Connecting the instances in the network allows for different data types to be passed to the instance of the class. Most classes implement a class server. This means the class is providing a pointer to itself on that server. To accept that pointer the accepting class must be of the "Object Type" and set the class as well.

Example: The _LMCAxis class shown below provides its own class instance in the "Control"-server. The user defined "MoveController" class has a client defined which is of the _LMCAxis class type.

<p align="center">
  <img src="./figures/lmc_class_server_network_connection.jpg" halign="center">
</p>

This can be configured in the properties window of the lmcX client in the class browser.
<p align="center">
  <img src="./figures/lmc_class_server_properties.jpg" halign="center">
</p>

The instance can now be used in the "MoveController" class as shown here.
```
IF lmcX.AxisStatus.ReadyToPowerOn THEN
    lmcX.PowerOn(Mode:=::_LMCAXIS_MOVEDIRECTION::LMCAXIS_MOVE_ANY_WAY);
END_IF;
```


# Hardware Network
The hardware network contains the SigmaTek instances for all the hardware cards that are connected to the PLC. All the motors and other inputs can be seen here.
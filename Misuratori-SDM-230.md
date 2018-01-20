Le specifiche dei misuratori Eastron SDM-230 sono disponibili alla [pagina del produttore](http://www.eastrongroup.com/productsview/72.html).

In particolare risulta utile, oltre al manuale utente per il setup iniziale, il documento che descrive il protocollo seriale, le caratteristiche di cablaggio ed i registri utili alla lettura delle misure: [Eastron_SDM230-Modbus_protocol_V1_2.pdf](http://www.eastrongroup.com/data/uploads/Eastron_SDM230-Modbus_protocol_V1_2.pdf).

## Cablaggio e connessione Moduli-PC

![modbus-rs485](https://github.com/fablabromagna-org/Conta-Spara/blob/master/docs/images/modbus_rs485.png)


![Cablaggio NodeMCU](https://github.com/fablabromagna-org/Conta-Spara/blob/master/docs/images/SDM230Sketch_bb.png)

## Indirizzi Modbus

**SDM230-Modbus Input Register Parameter**

| Address(Register) | Description | Units | Address Hex <br>Hi Byte | Address Hex <br>Lo Byte |
| ----------------- | ----------- | ----- | ----------------------- | ----------------------- |
|30001 | Line to neutral volts. |Volts |00 |00|
|30007 |Current. |Amps| 00| 06|
|30013 |Active power. |Watts| 00| 0C|
|30019 |Apparent power |VoltAmps| 00| 12|
|30025 |Reactive power |VAr| 00| 18|
|30031 |Power factor |None| 00| 1E|
|30037 |Phase angle. |Degree| 00| 24|
|30071 |Frequency |Hz| 00| 46|
|30073 |Import active energy |kwh| 00| 48|
|30075 |Export active energy |kwh| 00| 4A|
|30077 |Import reactive energy |kvarh| 00| 4C|
|30079 |Export reactive energy |kvarh| 00| 4E|
|30085 |Total system power demand |W| 00| 54|
|30087 |Maximum total system power demand |W |00| 56|
|30089 |Current system positive power demand |W| 00| 58|
|30091 |Maximum system positive power demand |W| 00| 5A|
|30093 |Current system reverse power demand |W| 00| 5C|
|30095 |Maximum system reverse power demand |W| 00| 5E|
|30259 |Current demand. |Amps| 01| 02|
|30265 |Maximum current demand. |Amps| 01| 08|
|30343 |Total active energy |kwh| 01| 56|
|30345 |Total reactive energy |kvarh| 01| 58|
|30385 |Current resettable total active energy |kwh| 01| 80|
|30387 |Current resettable total reactive energy |kvarh| 01| 82|

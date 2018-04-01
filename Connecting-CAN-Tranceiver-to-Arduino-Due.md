The CAN transceiver used is: SN65HVD231QDRG4Q1

## Pinouts:
### Tranceiver:
![image](https://user-images.githubusercontent.com/24502666/38176204-348dce48-35a8-11e8-9b49-ec25e967e227.png)

### Due:
![image](https://user-images.githubusercontent.com/24502666/38176230-905ab682-35a8-11e8-9eb6-903ab7042a67.png)

Make the following connections:
| Tranceiver  | Due  |   |   |   |
|---|---|---|---|---|
| D  | CAN_TX  |   |   |   |
| R  | CAN_RX  |   |   |   |
| VCC  | 3.3V  |   |   |   |
| GND  | GND  |   |   |   |
| RS | GND  |   |   |   |
| Vref  | No connection  |   |   |   |

At least 1 pair of CANH and CANL must have 120k Ohms across it. Ideally 2 pairs (but not more). This is done to prevent signal reflection.

For each CANH (i.e. for multiple tranceivers), connect them to each other (e.g. on a bus).
For each CANL, connect them to each other.

## References:
http://www.ti.com/lit/ds/symlink/sn65hvd231q.pdf
https://www.boxelectronica.com/img/cms/due_1.png
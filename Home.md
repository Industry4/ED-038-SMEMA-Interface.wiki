Welcome to the ED-038-SMEMA-Interface wiki!

![image](https://github.com/user-attachments/assets/6244787d-97db-4d2e-b709-4e53b408edc7)

## Power Supply
The Brainboxes ED-038 requires a power supply of 5-30v. The SMEMA specification operates _up-to_ 30v. So you can choose any voltage power supply between 5 and 30 voltage.

## Upstream SMEMA 14 Contact Wiring Pin Out

'Upstream' refers to the connection of the machine you are connecting to. So from the perspective of the machine you are connecting to. You connect this to the machine's Upstream SMEMA connection.

| Brainboxes ED-038 | 5-30v Supply | SMEMA 14 Contact | Use              |   | Colour | 
| ----------------- | ------------ | ---------------- | ---------------- | - |------- |
| NO 0              |              | 1                | Machine Ready    | + | White  |
| COM 0             |              | 2                | Machine Ready    | - | Blue   |
|                   | Connected    | 3                | Good Board Ready | + | Green  |
| DIO 0             |              | 4                | Good Board Ready | - | Yellow |
|                   | Connected    | 7                | Bad Board Ready  | + | Red    |
| DIO 1             |              | 8                | Bad Board Ready  | - | Black  |

_The colour coding is not important and is not an industry standard but is used for the cables we supply:_

* [SMEMA Male Dongles](https://www.4ir.uk/products/smema-male-to-rj12-male-dongles/)
* [SMEMA Female Dongles](https://www.4ir.uk/products/smema-female-to-rj12-male-dongles/)


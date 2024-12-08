## Why use a Brainboxes ED-038 for SMEMA connections?
We demonstrate the use of a [Brainboxes ED-038](https://www.smartfactorydirect.com/brainboxes-ed-038) with a remote Ethernet connection to computer running [MultiPlug](https://www.multiplug.app) with the Extensions [MultiPlug.Ext.SMEMA](https://github.com/Industry4/MultiPlug.Ext.SMEMA) and [MultiPlug.Ext.Brainboxes](https://github.com/Industry4/MultiPlug.Ext.Brainboxes) to create a remote controllable SMEMA Connection between one or two SMEMA machine(s). [MultiPlug.Ext.Hermes](https://github.com/Industry4/MultiPlug.Ext.Hermes) can be used instead of MultiPlug.Ext.SMEMA for [The Hermes Standard](https://www.the-hermes-standard.info/) connections.

If you require a all-in-one solution the [SMEMA Ethernet Adaptor](https://www.smema-ethernet-adaptor.info) and the [SMEMA Hermes Adaptor](https://www.the-hermes-standard-smema-adaptor.info/) will do this job. The Brainboxes ED-038 can operate without our Software and bespoke software can be created to communicate with it directly.

![image](https://github.com/user-attachments/assets/6244787d-97db-4d2e-b709-4e53b408edc7)

## Power Supply
The Brainboxes ED-038 requires a power supply of 5-30v. The SMEMA specification operates _up-to_ 30v. So you can choose any voltage power supply between 5 and 30 voltage.

## Downstream SMEMA 14 Contact Wiring Pin Out

'Downstream' refers to the connection of the machine you are connecting to. So from the perspective of the machine you are connecting to. You connect this to the machine's Downstream SMEMA connection.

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

## Upstream SMEMA 14 Contact Wiring Pin Out

'Upstream' refers to the connection of the machine you are connecting to. So from the perspective of the machine you are connecting to. You connect this to the machine's Upstream SMEMA connection.

| Brainboxes ED-038 | 5-30v Supply | SMEMA 14 Contact | Use              |   | Colour | 
| ----------------- | ------------ | ---------------- | ---------------- | - |------- |
|                   | Connected    | 1                | Machine Ready    | + | White  |
| DIO 2             |              | 2                | Machine Ready    | - | Blue   |
| NO 1              |              | 3                | Good Board Ready | + | Green  |
| COM 1             |              | 4                | Good Board Ready | - | Yellow |
| NO 2              |              | 7                | Bad Board Ready  | + | Red    |
| COM 2             |              | 8                | Bad Board Ready  | - | Black  |

_The colour coding is not important and is not an industry standard but is used for the cables we supply:_

* [SMEMA Male Dongles](https://www.4ir.uk/products/smema-male-to-rj12-male-dongles/)
* [SMEMA Female Dongles](https://www.4ir.uk/products/smema-female-to-rj12-male-dongles/)

## Software

### Quick start Recipes

* [MultiPlug.Ext.SMEMA.json](https://raw.githubusercontent.com/Industry4/ED-038-SMEMA-Interface/refs/heads/main/docs/recipes/MultiPlug.Ext.SMEMA.json)
* [MultiPlug.Ext.Brainboxes.json](https://raw.githubusercontent.com/Industry4/ED-038-SMEMA-Interface/refs/heads/main/docs/recipes/MultiPlug.Ext.Brainboxes.json)
* [MultiPlug.Ext.Network.SSDP.json](https://raw.githubusercontent.com/Industry4/ED-038-SMEMA-Interface/refs/heads/main/docs/recipes/MultiPlug.Ext.Network.SSDP.json)
* [AllRecipes.json](https://raw.githubusercontent.com/Industry4/ED-038-SMEMA-Interface/refs/heads/main/docs/recipes/AllRecipes.json)

_Right click and use Save link as_

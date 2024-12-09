## Why use a Brainboxes ED-038 for SMEMA connections?
We demonstrate the use of a [Brainboxes ED-038](https://www.smartfactorydirect.com/brainboxes-ed-038) with a remote Ethernet connection to computer running [MultiPlug](https://www.multiplug.app) with the Extensions [MultiPlug.Ext.SMEMA](https://github.com/Industry4/MultiPlug.Ext.SMEMA) and [MultiPlug.Ext.Brainboxes](https://github.com/Industry4/MultiPlug.Ext.Brainboxes) to create a remote controllable SMEMA Connection between one or two SMEMA machine(s). [MultiPlug.Ext.Hermes](https://github.com/Industry4/MultiPlug.Ext.Hermes) can be used instead of MultiPlug.Ext.SMEMA for [The Hermes Standard](https://www.the-hermes-standard.info/) connections.

If you require a all-in-one solution the [SMEMA Ethernet Adaptor](https://www.smema-ethernet-adaptor.info) and the [SMEMA Hermes Adaptor](https://www.the-hermes-standard-smema-adaptor.info/) will do this job. The Brainboxes ED-038 can operate without our Software and bespoke software can be created to communicate with it directly.

![image](https://github.com/user-attachments/assets/f7f2e301-ee21-40a7-be8b-3b3771d3a440)


## Power Supply
The Brainboxes ED-038 requires a power supply of 5-30v. The [SMEMA specification](https://ocmmanufacturing.com/wp-content/uploads/2016/01/IPC-SMEMA-9851.pdf) operates _up-to_ 30v. So you can choose any voltage power supply between 5 and 30 voltage and use this power supply for both the ED-038 and SMEMA signals.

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
* Brainboxes [offers a SDK](https://www.brainboxes.com/faq/how-do-i-install-the-brainboxesio-net-api) to create your own software to control their I/O devices.

### Using MultiPlug and MultiPlug Extensions
The same software that is used to operate our [SMEMA Ethernet Adaptor](https://www.smema-ethernet-adaptor.info) can run on a Windows PC and can connect to the ED-038 remotely via Ethernet.

### How? - Here's How
1.  [Download](https://www.multiplug.app) MultiPlug for Windows
2. Within MultiPlug, navigate to **/extensions/multiplug.ext.nuget/**
3. Install the Extensions: MultiPlug.Ext.SMEMA, MultiPlug.Ext.Brainboxes and MultiPlug.Ext.Network.SSDP
4. Restart MultiPlug
5. The Extensions will have to be Enabled and Started from the location **/settings/extensions/**
6. You can then apply some quick start Recipes (Recipes are the settings)
7. Sideload the Recipes [below](#quick-start-recipes) (you can use AllRecipes.json as it contains all 3) **/extensions/multiplug.ext.recipe.file/sideload/**
8. Sideload by navigating to **/extensions/multiplug.ext.recipe.file/sideload/**
9. Then 'Push to MultiPlug' **/extensions/multiplug.ext.recipe.file/**
10. Click 'Deploy' at the top of the screen.
11. Navigate to **/extensions/multiplug.ext.brainboxes/** A Device with a IP Address of 0.0.0.0 should be displayed. Delete the other other device that has been discovered, but remember the IP Address.
12. Change this to the IP Address of the ED-038

![image](https://github.com/user-attachments/assets/e2673d1c-976f-42b7-ba3b-8d7a1534a986)

13. Save
13. Click 'Deploy Pending'
14. Click Connect

![image](https://github.com/user-attachments/assets/cd6d19bc-552a-42b3-9f3b-da2dcaa03c70)

15. If a connection doesn't occur trying restarting MultiPlug by navigating to **/settings/**
16. Navigate to **/apps/multiplug.ext.smema/ipc-smema-9851-monitor/** to change the Interlocks.

![image](https://github.com/user-attachments/assets/a6a13533-3e43-4a51-8363-cada66615aff)

### Quick start Recipes

* [MultiPlug.Ext.SMEMA.json](https://raw.githubusercontent.com/Industry4/ED-038-SMEMA-Interface/refs/heads/main/docs/recipes/MultiPlug.Ext.SMEMA.json)
* [MultiPlug.Ext.Brainboxes.json](https://raw.githubusercontent.com/Industry4/ED-038-SMEMA-Interface/refs/heads/main/docs/recipes/MultiPlug.Ext.Brainboxes.json)
* [MultiPlug.Ext.Network.SSDP.json](https://raw.githubusercontent.com/Industry4/ED-038-SMEMA-Interface/refs/heads/main/docs/recipes/MultiPlug.Ext.Network.SSDP.json)
* [AllRecipes.json](https://raw.githubusercontent.com/Industry4/ED-038-SMEMA-Interface/refs/heads/main/docs/recipes/AllRecipes.json)

_Right click and use Save link as_

## Installation Support
* Contact us at hello@4IR.UK

## Brainboxes Documents and Support
* [Brainboxes Support](https://www.brainboxes.com/faq)
* [ED-038 Datasheet](https://www.brainboxes.com/files/catalog/product/ED/ED-038/documents/ED-038-datasheet.pdf)
* [ED Range Manual](https://www.brainboxes.com/files/catalog/product/ED/ED-038/documents/ED%20Range%20Manual.pdf)



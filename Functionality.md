# Supported Home Connect Functionality

This plugin supports the following general functionality for different appliance types:

|                                 | CleaningRobot | CoffeeMaker | CookProcessor | Dishwasher | Dryer/ Washer/ WasherDryer | FridgeFreezer / Freezer / Refrigerator / WineCooler | Hob    | Hood                 | Oven            |
| ------------------------------- | :-----------: | :---------: | :-----------: | :--------: | :------------------------: | :-------------------------------------------------: | :----: | :------------------: | :-------------: |
| **Power on/off**                | Read/Write    | Read/Write  | Read/Write    | Read/Write | Read                       | Read                                                | Read   | Read/Write           | Read/Write      |
| **Door open/closed**            | -             | Read        | -             | Read       | Read                       | Read                                                | -      | -                    | Read            |
| **Program select/start/stop**   | Read/Write    | Read/Write  | -             | Read/Write | Read/Write                 | -                                                   | -      | Read/Write :tornado: | Read :no_entry: |
| **Program finished event**      | Notify        | -           | Notify        | Notify     | Notify                     | -                                                   | Notify | Notify               | Notify          |
| **Program aborted event**       | Notify        | -           | Notify        | Notify     | Notify                     | -                                                   | -      |                      | Notify          |
| **Program time remaining**      | -             | Read        | Read          | Read       | Read                       | -                                                   | -      | Read                 | Read            |
| **Operation state active**      | Read          | Read        | Read          | Read       | Read                       | -                                                   | Read   | Read                 | Read            |
| **Operation state status**      | Read          | Read        | Read          | Read       | Read                       | -                                                   | Read   | -                    | Read            |
| **Remote/local control status** | -             | Read        | -             | Read       | Read                       | -                                                   | Read   | Read                 | Read            |

* This plugin has only been [[tested with a few appliance types|Testing]].
* :no_entry: Oven appliances cannot be controlled by this plugin due to the required [[Home Connect Authorisation Scopes|Scopes]] not being granted.
* :tornado: For most appliance types a HomeKit `Switch` is created for each program that the appliance supports. However, for Hood appliances more appropriate `Fan` and `Lightbulb` service types are used. See [HomeKit Services and Characteristics](https://github.com/thoukydides/homebridge-homeconnect/wiki/HomeKit-Mapping#fan-and-lightbulb-services-for-hood-appliances) for more details.

## Cleaning Appliances

Some additional functionality is supported for cleaning appliances:

|                                       | CleaningRobot | Dishwasher | Dryer | Washer | WasherDryer |
| ------------------------------------- | :-----------: | :--------: | :---: | :----: | :---------: |
| **Battery level and charging status** | Read          | -          | -     | -      | -           |
| **Dust box full event**               | Notify        | -          | -     | -      | -           |
| **Robot stuck event**                 | Notify        | -          | -     | -      | -           |
| **Robot lost event**                  | Notify        | -          | -     | -      | -           |

## Cooking Appliances

Some additional functionality is supported for cooking appliances:

|                                | CoffeeMaker | CookProcessor | Hob    | Hood                         | Oven   |
| ------------------------------ | :---------: | :-----------: | :----: | :--------------------------: | :----: |
| **Fan speed/auto control**     | -           | -             |        | Read/Write :crossed_fingers: | -      |
| **Functional light control**   | -           | -             |        | Read/Write :crossed_fingers: | -      |
| **Ambient light control**      | -           | -             |        | Read/Write :crossed_fingers: | -      |
| **Timer finished event**       | -           | -             | Notify |                              | Notify |
| **Preheat finished event**     | -           | -             | Notify |                              | Notify |
| **Bean container empty event** | Notify      | -             | -      | -                            | -      |
| **Water tank empty event**     | Notify      | -             | -      | -                            | -      |
| **Drip tray full event**       | Notify      | -             | -      | -                            | -      |

* :crossed_fingers: Control of the fan and light(s) in Hood appliances has been implemented but not been fully tested. Please add any feedback to [issue #2](https://github.com/thoukydides/homebridge-homeconnect/issues/2).

## Cooling Appliances

Some additional functionality is supported for cooling appliances:

|                                     | Freezer    | FridgeFreezer | Refrigerator | WineCooler |
| ----------------------------------- | :--------: | :-----------: | :----------: | :--------: |
| **Freezer door alarm event**        | Notify     | Notify        | -            | -          |
| **Refrigerator door alarm event**   | -          | Notify        | Notify       | -          |
| **Freezer temperature alarm event** | Notify     | Notify        | -            | -          |
| **Freezer super mode**              | Read/Write | Read/Write    | -            | -          |
| **Refrigerator super mode**         | -          | Read/Write    | Read/Write   | -          |
| **Eco mode**                        | Read/Write | Read/Write    | Read/Write   | -          |
| **Sabbath mode**                    | Read/Write | Read/Write    | Read/Write   | Read/Write |
| **Vacation mode**                   | -          | Read/Write    | Read/Write   | -          |
| **Fresh mode**                      | -          | Read/Write    | Read/Write   | -          |

# If This Then That (IFTTT) Comparison

One of the official ways to integrate Home Connect appliances with other ecosystems is via their [ITTTT](https://ifttt.com) services. This page summarises which IFTTT triggers and actions have corresponding functionality provided by this plugin.

In many cases where IFTTT provides more capabilities than this plugin it is due to Home Connect API limitations; either the functionality is not exposed by the documented public [API](https://developer.home-connect.com/docs), or (in the case of Oven appliances) the required authorisation [[Scopes]] are not granted. In other cases it is because there are no appropriate [[HomeKit Services and Characteristics|HomeKit Mapping]].

IFTTT does not support all of the Home Connect appliance types that are handled by this plugin. It also omits some functionality that this plugin implements. Neither of these are listed here.

## [Home Connect Coffee Machine](https://ifttt.com/hc_coffee_machine) (CoffeeMaker)

### Triggers

| IFTTT Trigger             | HomeKit Equivalent                                                   |
| ------------------------- | -------------------------------------------------------------------- |
| Coffee machine turned on  | :heavy_check_mark: Power `Switch`                                    |
| Coffee machine turned off | :heavy_check_mark: Power `Switch`                                    |
| Coffee machine started    | :heavy_check_mark: Program `Switch` (configurable) and `Active`      |
| Out of beans              | :heavy_check_mark: `Stateless Programmable Switch`                   |
| Out of water              | :heavy_check_mark: `Stateless Programmable Switch`                   |
| Child lock deactivated    | :heavy_multiplication_x: Not supported (no API event)                |

### Actions

| IFTTT Action                  | HomeKit Equivalent                                 |
| ----------------------------- | -------------------------------------------------- |
| Start coffee program          | :heavy_check_mark: Program `Switch` (configurable) |
| Start coffee milk mix program | :heavy_check_mark: Program `Switch` (configurable) |
| Start coffee world program    | :heavy_check_mark: Program `Switch` (configurable) |
| Start milk program            | :heavy_check_mark: Program `Switch` (configurable) |
| Stop program                  | :heavy_check_mark: Program `Switch` (configurable) |
| Turn on coffee machine        | :heavy_check_mark: Power `Switch`                  |
| Turn off coffee machine       | :heavy_check_mark: Power `Switch`                  |

## [Home Connect Cooktop](https://ifttt.com/hc_hob) (Hob)

### Triggers

| IFTTT Trigger                | HomeKit Equivalent                                    |
| ---------------------------- | ----------------------------------------------------- |
| Cooktop turned on            | :heavy_check_mark: Power `Switch`                     |
| Cooktop turned off           | :heavy_check_mark: Power `Switch`                     |
| Cooktop heating started      | :question: *Need to check...*                         |
| Cooktop clock timer elapsed  | :heavy_check_mark: `Stateless Programmable Switch`    |
| Cooking sensor battery empty | :heavy_multiplication_x: Not supported (no API event) |
| Child lock deactivated       | :heavy_multiplication_x: Not supported (no API event) |

### Actions

IFTTT does not support any actions for Hob appliances.

## [Home Connect Dishwasher](https://ifttt.com/hc_dishwasher) (Dishwasher)

### Triggers

| IFTTT Trigger                | HomeKit Equivalent                                                                                |
| ---------------------------- | ------------------------------------------------------------------------------------------------- |
| Dishwasher turned on         | :heavy_check_mark: Power `Switch`                                                                 |
| Dishwasher turned off        | :heavy_check_mark: Power `Switch`                                                                 |
| Cycle starts                 | :heavy_check_mark: Program `Switch` (configurable) and `Active`                                   |
| Cycle is complete            | :heavy_check_mark: Program `Switch` (configurable), `Active`, and `Stateless Programmable Switch` |
| Door opened                  | :heavy_check_mark: `Current Door State`                                                           |
| Door closed                  | :heavy_check_mark: `Current Door State`                                                           |
| Salt supply running low      | :heavy_multiplication_x: Not supported (no API event)                                             |
| Rinse aid supply running low | :heavy_multiplication_x: Not supported (no API event)                                             |

### Actions

| IFTTT Action           | HomeKit Equivalent                  |
| ---------------------- | ----------------------------------- |
| Start program          | :heavy_check_mark: Program `Switch` (configurable) |
| Start selected program | :x: Not currently implemented       |
| Stop program           | :heavy_check_mark: Program `Switch` (configurable) |
| Turn on dishwasher     | :heavy_check_mark: Power `Switch`   |
| Turn off dishwasher    | :heavy_check_mark: Power `Switch`   |

## [Home Connect Dryer](https://ifttt.com/hc_dryer) (Dryer and WasherDryer)

### Triggers

| IFTTT Trigger                | HomeKit Equivalent                                                                                |
| ---------------------------- | ------------------------------------------------------------------------------------------------- |
| Cycle starts                 | :heavy_check_mark: Program `Switch` (configurable), `Active`                                      |
| Cycle is complete            | :heavy_check_mark: Program `Switch` (configurable), `Active`, and `Stateless Programmable Switch` |
| Door opened                  | :heavy_check_mark: `Current Door State`                                                           |
| Door closed                  | :heavy_check_mark: `Current Door State`                                                           |
| Condensate container is full | :heavy_multiplication_x: Not supported (no API event)                                             |
| Lint filter is full          | :heavy_multiplication_x: Not supported (no API event)                                             |

### Actions

| IFTTT Action            | HomeKit Equivalent                                      |
| ----------------------- | ------------------------------------------------------- |
| Start automatic program | :heavy_check_mark: Program `Switch` (configurable)      |
| Start time program      | :heavy_check_mark: Program `Switch` (configurable)      |
| Start selected program  | :x: Not currently implemented                           |
| Stop program            | :heavy_check_mark: Program `Switch` (configurable)      |
| Pause program           | :heavy_check_mark: `Active`                             |
| Resume program          | :heavy_check_mark: `Active`                             |
| Turn off dryer          | :heavy_multiplication_x: Not supported (no API support) |

## [Home Connect Fridge Freezer](https://ifttt.com/hc_fridge) (FridgeFreezer, Freezer, and Refrigerator)

### Triggers

| IFTTT Trigger                   | HomeKit Equivalent                                                                        |
| ------------------------------- | ----------------------------------------------------------------------------------------- |
| Refrigerator door opened        | :heavy_check_mark: `Current Door State` (does not distinguish between fridge and freezer) |
| Freezer door opened             | :heavy_check_mark: `Current Door State` (does not distinguish between fridge and freezer) |
| Refrigerator door open too long | :heavy_check_mark: `Stateless Programmable Switch`                                        |
| Freezer door open too long      | :heavy_check_mark: `Stateless Programmable Switch`                                        |
| Freezer temperature too high    | :heavy_check_mark: `Stateless Programmable Switch`                                        |

### Actions

| IFTTT Action                             | HomeKit Equivalent              |
| ---------------------------------------- | ------------------------------- |
| Set refrigerator temperature             | :x: No suitable HomeKit service |
| Set freezer temperature                  | :x: No suitable HomeKit service |
| Activate refrigerator Super Cooling mode | :x: Not currently implemented   |
| Activate freezer Super Freezing mode     | :x: Not currently implemented   |

## [Home Connect Hood](https://ifttt.com/hc_hood) (Hood)

### Triggers

| IFTTT Trigger                                 | HomeKit Equivalent                                                      |
| --------------------------------------------- | ----------------------------------------------------------------------- |
| Hood turned on                                | :heavy_check_mark: Power `Switch`, `Fan`, `Active`, and `Status Active` |
| Hood turned off                               | :heavy_check_mark: Power `Switch`, `Fan`, `Active`, and `Status Active` |
| Carbon filter saturation nearly reached       | :heavy_multiplication_x: Not supported (no API event)                   |
| Grease filter saturation reached              | :heavy_multiplication_x: Not supported (no API event)                   |
| Regenerative carbon filter saturation reached | :heavy_multiplication_x: Not supported (no API event)                   |

### Actions

| IFTTT Action              | HomeKit Equivalent                        |
| ------------------------- | ----------------------------------------- |
| Start program             | :heavy_check_mark: `Fan`                  |
| Turn on ambient light     | :heavy_check_mark: Ambient `Lightbulb`    |
| Turn off ambient light    | :heavy_check_mark: Ambient `Lightbulb`    |
| Turn on functional light  | :heavy_check_mark: Functional `Lightbulb` |
| Turn off functional light | :heavy_check_mark: Functional `Lightbulb` |
| Turn on hood              | :heavy_check_mark: Power `Switch`         |
| Turn off hood             | :heavy_check_mark: Power `Switch`         |

## [Home Connect Oven](https://ifttt.com/hc_oven) (Oven)

### Triggers

| IFTTT Trigger               | HomeKit Equivalent                                                                                |
| --------------------------- | ------------------------------------------------------------------------------------------------- |
| Oven turned on              | :heavy_check_mark: Power `Switch`                                                                 |
| Oven turned off             | :heavy_check_mark: Power `Switch`                                                                 |
| Oven started                | :heavy_check_mark: Program `Switch` (configurable) and `Active`                                   |
| Oven finished               | :heavy_check_mark: Program `Switch` (configurable), `Active`. and `Stateless Programmable Switch` |
| Oven clock timer elapsed    | :heavy_check_mark: `Stateless Programmable Switch`                                                |
| Preheat temperature reached | :heavy_check_mark: `Stateless Programmable Switch`                                                |
| Door opened                 | :heavy_check_mark: `Current Door State`                                                           |
| Door closed                 | :heavy_check_mark: `Current Door State`                                                           |
| Child lock deactivated      | :heavy_multiplication_x: Not supported (no API event)                                             |

### Actions

| IFTTT Action       | HomeKit Equivalent                                                     |
| ------------------ | ---------------------------------------------------------------------- |
| Start heating mode | :heavy_multiplication_x: Not supported (requires `Oven-Control` scope) |
| Preheat oven       | :heavy_multiplication_x: Not supported (requires `Oven-Control` scope) |
| Stop program       | :heavy_multiplication_x: Not supported (requires `Oven-Control` scope) |
| Turn on oven       | :heavy_check_mark: Power `Switch`                                      |
| Turn off oven      | :heavy_check_mark: Power `Switch`                                      |

The lack of [[Oven-Scope|Scopes]] can be overcome by using [homebridge-ifttt](https://www.npmjs.com/package/homebridge-ifttt) to trigger [IFTTT Maker Webhooks](https://ifttt.com/maker_webhooks).

## [Home Connect Roxxter](https://ifttt.com/hc_cleaning_robot) (CleaningRobot)

### Triggers

| IFTTT Trigger   | HomeKit Equivalent                                                                |
| --------------- | --------------------------------------------------------------------------------- |
| Roxxter started | :heavy_check_mark: Program `Switch` (configurable), `Active`, and `Status Active` |

### Actions

| IFTTT Action         | HomeKit Equivalent                                 |
| -------------------- | -------------------------------------------------- |
| Clean map            | :heavy_check_mark: Program `Switch` (configurable) |
| Go home              | :heavy_check_mark: Program `Switch` (configurable) |
| Change cleaning mode | :x: Not currently implemented                      |
| Stop program         | :heavy_check_mark: Program `Switch` (configurable) |
| Pause program        | :heavy_check_mark: `Active`                        |
| Resume program       | :heavy_check_mark: `Active`                        |

## [Home Connect Washer](https://ifttt.com/hc_washer) (Washer and WasherDryer)

### Triggers

| IFTTT Trigger          | HomeKit Equivalent                                                                                |
| ---------------------- | ------------------------------------------------------------------------------------------------- |
| Cycle starts           | :heavy_check_mark: Program `Switch` (configurable), `Active`                                      |
| Cycle is complete      | :heavy_check_mark: Program `Switch` (configurable), `Active`, and `Stateless Programmable Switch` |
| Door opened            | :heavy_check_mark: `Current Door State`                                                           |
| Door closed            | :heavy_check_mark: `Current Door State`                                                           |
| i-Dos content 1 is low | :heavy_multiplication_x: Not supported (no API event)                                             |
| i-Dos content 2 is low | :heavy_multiplication_x: Not supported (no API event)                                             |

### Actions

| IFTTT Action           | HomeKit Equivalent                                      |
| ---------------------- | ------------------------------------------------------- |
| Start program          | :heavy_check_mark: Program `Switch` (configurable)      |
| Start selected program | :x: Not currently implemented                           |
| Stop program           | :heavy_check_mark: Program `Switch` (configurable)      |
| Pause program          | :heavy_check_mark: `Active`                             |
| Resume program         | :heavy_check_mark: `Active`                             |
| Turn off washer        | :heavy_multiplication_x: Not supported (no API support) |

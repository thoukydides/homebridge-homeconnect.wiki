# Tested Appliances

This plugin was developed and tested with:
* [Siemens iQ700 Dishwasher](https://www.siemens-home.bsh-group.com/uk/productlist/SN678D06TG) (SN678D06TG/53)
* [Siemens iQ700 Induction Hob](https://www.siemens-home.bsh-group.com/uk/productlist/EX677LYV1E) (EX677LYV1E/06)
* [Siemens iQ700 Single Oven](https://www.siemens-home.bsh-group.com/uk/productlist/HB678GBS6B) (HB678GBS6B/58)

## Simulators

Some additional testing was performed using the [Home Connect appliance simulators](https://developer.home-connect.com/simulator). These support very basic (and not especially accurate) versions of the following appliance types:
* `CoffeeMaker`
* `Dishwasher`
* `Dryer`
* `FridgeFreezer`
* `Oven`
* `Washer`

## Mock Appliances

The plugin also implements some simple mock appliances that are used to test other appliance types, or features that are not supported by the physical or simulated appliances listed above. These are enabled by setting the `Mock Appliances` debug option in the [`config.json`](config.json) file.
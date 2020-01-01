# HomeKit Apps

Apple's Home app (as of iOS 13) does not support the full functionality of this plugin:
* It does not display non-standard HomeKit services, such as the `Home Appliance` service used by this plugin. This results in most of the appliance status not being visible.
* It does not allow an accessory's **Identify** routine to be triggered. This is needed to ask this plugin to write information about an appliance to the Homebridge log file, e.g. a template configuration for customising programs.
* It only shows numeric labels for `Stateless Programmable Switch` services instead of their names. These are used for triggering HomeKit automation from appliance events.

## Recommended HomeKit Apps

The following third-party HomeKit apps are recommended for use with this plugin:
* Matthias Hochgatterer's [Home+](http://hochgatterer.me/home/) *(recommended)*
* Elgato's [Eve](https://www.elgato.com/en/eve/eve-app) *(free)*

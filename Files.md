# Files Storing Plugin State

This plugin stores state in a few different files within the `~/.homebridge` directory (or whichever directory Homebridge has been configured to use via its `-U` option).

## Homebridge Platform Accessory

## Configuration Schema

This plugin dynamically generates a configuration schema in `~/.homebridge/.homebridge-homeconnect-v1.schema.json` that is used by the [homebridge-config-ui-x](https://github.com/oznu/homebridge-config-ui-x) graphical settings editor. While Home Connect authorisation is pending this is updated with a link to the authorisation webpage. After a connection has been successfully established it is updated again with appropriate configuration options for the connected appliances.

This file can be safely deleted. It is regenerated when the plugin starts, when authorisation is required, and when the appliance capabilities change.

## Plugin Persistent Cache

This plugin maintains its own persistent cache in `~/.homebridge/homebridge-homeconnect/persist`:
* `94a08da1fecbb6e8b46990538c7b50b2` *(MS5 hash of `token`)*: This file holds the OAuth tokens used to access the Home Connect API. The client will need to be re-authorised if this file is deleted.
* `130b9cf2dc079eb8116e6fca2c2ec001` *(MS5 hash of `config.schema.json`)*: This file is used to store the raw details used to construct the dynamic configuration schema. If it is removed then some options may be lost from the configuration schema until the appliance capabilities have been read again.
* All other files in the directory are used to cache appliance capabilities. This avoids the need to request the information from the Home Connect API every time the plugin starts, making it less likely that [[Home Connect Rate Limiting|Rate Limits]] will be applied. It also provides a fallback in case the appliance capabilities cannot be read for any reason (e.g. if the appliance is not currently connected or it is in an unsuitable state). Deleting these files forces the plugin to request the information from the appliances next time it starts; some functionality will be missing until this has happened.
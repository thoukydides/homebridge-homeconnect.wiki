# Experimental Feature Flags

The plugin implements some experimental features that can be enabled via the `experimental` array in the [`config.json`](config.json) file. These include behavioural overrides, architectural deviations, incomplete or provisional implementations, short-lived experiments, and features with a high support burden.

Experimental features are provided without guarantees. Issues that are specific to experimental features may not be investigated or resolved. Features may be modified or removed in future releases without notice.

The currently defined feature flags are described below.

## `Disconnected as Off`

The physical power button on some Home Connect appliances (most commonly washing machines and tumble dryers) disables or powers down their internal Wi-Fi module. When this occurs, it is not possible to distinguish between the appliance being switched off, disconnected from the mains, or losing its internet connection. The Home Connect API reports all of these cases identically as `DISCONNECTED`.

As a result, the plugin cannot determine whether the appliance is powered off or simply unreachable. By default, this condition is treated as a communication failure, and reported as HAP status `SERVICE_COMMUNICATION_FAILURE` (`-70402`), which the Apple Home app displays as **Not Responding**. This matches the behaviour of native HomeKit accessories that are unreachable.

The `Disconnected as Off` experimental feature flag modifies this behaviour so that disconnected appliances are treated as being powered off instead of reporting an error. This may be preferable for some users, but it introduces ambiguity: if the appliance has connectivity issues, it may still be powered on and actively running a program. Automations and status displays may therefore behave incorrectly under this mode.

Most other HomeKit services and characteristics will continue to reflect the last valid state reported by the Home Connect API prior to the disconnection, which may no longer represent the actual state of the appliance.

## `Quieter Delayed Initialisation`

When the plugin starts it needs to query the appliance capabilities before exposing the appropriate services and characteristics to HomeKit. If an appliance is disconnected from the Home Connect servers (e.g. completely powered off) then the initialisation or some (or all) features for that appliance will be delayed until communications can be established, during which time the accessory will be non-responsive in the Apple Home app.

If this initialisation takes longer than 10 seconds then **"Appliance initialisation is taking longer than expected some functionality will be limited until all features are ready"** is logged. By default an additional **"Waiting for N feature(s) to finish initialising"** message is logged every 5 minutes to highlight why the accessory is not fully functional.

The `Quieter Delayed Initialisation` experimental feature flag increases the interval between these follow-up log messages to 1 hour.
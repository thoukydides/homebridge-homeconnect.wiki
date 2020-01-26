# Error Messages

Like most Homebridge plugins, this plugin logs information at different levels based on its severity:
* **Error** *(red bold)*: Errors that might be important. This is also used to highlight the authorisation URL.
* **Warn** *(yellow)*: Something unusual has happened that may merit special attention, e.g. restricted functionality due to a configuration error.
* **Log** *(white)*: Normal activity.
* **Debug** *(grey)*: This is used for more verbose and technical information that is useful for debugging problems with this plugin. It includes stack backtraces for errors, and a list of all Home Connect API requests that are issued.

The **Debug** log level is hidden unless Homebridge is run with `-D` added to its command line. Please enable this when reporting an issue with this plugin. It is very difficult to debug issues without this level of logging.

Note that Homebridge supports a second debug mode enabled using the `DEBUG=*` environment variable. This enables tracing of [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS) HomeKit exchanges. It does not affect logging by this plugin, and is rarely useful.

## Home Connect API Errors

All errors returned by the Home Connect API are written to the Homebridge log file. In most cases these do **not** indicate a problem with this plugin.

An incomplete list of Home Connect API errors can be found in the [API Errors](https://developer.home-connect.com/docs/general/apierrors) documentation.

Some common cases are described in the following sections.

### Home Connect API Unavailable

The Home Connect service is sometimes unavailable, e.g. during maintenance. When this happens requests from this plugin are rejected with a variety of error messages. These include:
* `Bad Gateway`
* `Proxy Error`
* `Gateway Timeout`
* `Gateway Time-out`
* `Internal Server Error`
* `Service Temporarily Unavailable`
* `Could not validate permissions to access HomeAppliance [500]`
* `HomeAppliance did not respond in time. [SDK.Error.HomeAppliance.Connection.Initialization.Failed]`
* `HomeAppliance did not respond to connection initialization requests in time, it might be offline [SDK.Error.HomeAppliance.Connection.Initialization.Failed]`
* `Timeout on Home Connect subsystem. Please try it again. [SDK.Error.504.GatewayTimeout]`
* `HomeAppliance is offline [SDK.Error.HomeAppliance.Connection.Initialization.Failed]`
* `Invalid response from Home Connect subsystem. Please try it again. [502]`
* `502 - "<!DOCTYPE HTML PUBLIC \"-//IETF//DTD HTML 2.0//EN\">\n<html><head>\n<title>502 Proxy Error</title>\n</head><body>\n<h1>Proxy Error</h1>\n<p>The proxy server received an invalid\r\nresponse from an upstream server.<br />\r\nThe proxy server could not handle the request <em><a href=\"/api/homeappliances/SIEMENS-EX677LYV1E-68A40E279BB3/status\">GET&nbsp;/api/homeappliances/SIEMENS-EX677LYV1E-68A40E279BB3/status</a></em>.<p>\nReason: <strong>Error reading from remote server</strong></p></p>\n</body></html>\n"`
* `503 - "The server was not able to produce a timely response to your request.\r\nPlease try again in a short while!"`
* `503 - "<!DOCTYPE HTML PUBLIC \"-//IETF//DTD HTML 2.0//EN\">\n<html><head>\n<title>503 Service Temporarily Unavailable</title>\n</head><body>\n<h1>Service Temporarily Unavailable</h1>\n<p>The server is temporarily unable to service your\nrequest due to maintenance downtime or capacity\nproblems. Please try again later.</p>\n</body></html>\n"`

In particularly serious cases it is not even possible to establish an HTTPS connection to the Home Connect server. This results error messages such as:
* `Client network socket disconnected before secure TLS connection was established`
* `connect ETIMEDOUT`

None of these are due to problems with this plugin. In most cases the plugin will recover when the Home Connect servers start responding correctly.

### Home Connect API Bugs

The Home Connect API has some ~~bugs~~ features. Some that generate unexpected and undocumented errors include:
* `HomeAppliance reported an error [BSH.Common.Error.InvalidUIDValue]`
  * This was returned when querying the supported programs for a Thermador Oven (PRD486WDHU/01) that does not support remote control. The Home Connect API has since been corrected to only return details for ovens that are fully supported. ([#2](https://github.com/thoukydides/homebridge-homeconnect/issues/2))
* `HomeAppliance reported an error [BSH.Common.Error.WriteRequest.NotAvailableByList]`
  * One cause of this is attempting to switch an Bosch Oven (HB678GBS6B/50) appliance to standby. This used to work.

### Expected Home Connect API Errors

Many errors are expected and unavoidable. This plugin attempts to minimise these cases, e.g. by only issuing a request if it is expected to succeed based on knowledge of the appliance state, and caching the results of requests that are not expected to change. This is done to reduce the risk of exceeding the [[Home Connect Rate Limits|Rate Limits]].

Some examples of expected errors include:
* At start-up this plugin needs to identify the appliance capabilities, e.g. whether a Hood supports ambient lighting. The only way to do this is to query the corresponding setting, which returns an error (e.g. `SDK.Error.UnsupportedSetting` from the physical appliances or `SDK.Simulator.InternalError` from the simulator) if the appliance does not support that functionality.
* After connection to an appliance has been lost and re-established it is necessary to poll the current state. This results in errors for state that is not currently available or not supported by the appliance (e.g. `SDK.Error.NoProgramSelected` when querying which program is selected).
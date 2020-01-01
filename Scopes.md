# Home Connect Scopes

Home Connect uses Authorisation Scopes to limit the permissions for monitoring or controlling different types of appliance.

Unfortunately, standard Home Connect Developer accounts do not grant access to all scopes, which restricts the functionality that this plugin can provide.

## `Oven-Control` Scope

The [Home Connect Developer Agreement](https://developer.home-connect.com/developer_agreement) says (in section 7):
> Certain additional permissions to those specified at: https://developer.home-connect.com/docs/authorization/scope may be granted to Clients of selected Users upon an individual check by HC and upon agreement of a separate partner agreement between the Parties, which is based on this Agreement.

The [Home Connect Authorization Scopes documentation](https://developer.home-connect.com/docs/authorization/scope) states that the Additional Partner Agreement is required for:
* `FridgeFreezer-Control`
* `Hob-Control`
* `Oven-Control`

However, it appears that the physical appliances allow `FridgeFreezer-Control` but restrict `FridgeFreezer-Images`. Additionally, the appliance simulator disallows `CookProcessor-Control` and `FridgeFreezer-Control`.

The net result of this is that it is not possible to use this plugin to control Oven appliances, other than switching their power on or off. Functionality is limited to read-only status and notification events.

Other Home Connect integrations have the same limitation, e.g. the [FHEM Wiki](https://wiki.fhem.de/wiki/HomeConnect) says:

> ### oven
> Control is currently not possible, but the status is displayed

## Requesting Additional Scopes

The Home Connect Developer Agreement suggests that permission to use these additional scopes may be granted via a Partner Agreement. Unfortunately, this is unlikely to be available to individuals because the Developer Agreement also says (in section 2.1):
> This Agreement shall only apply to business Users. HC will not conclude any agreements based on these provisions with consumers within the meaning of Section 13 of the German Civil Code (*Bürgerliches Gesetzbuch,* “BGB”).

However, Home Connect developer support invite [contact](https://developer.home-connect.com/support/contact) with any questions...

## Workaround using IFTTT

Home Connect Ovens can be controlled using the [IFTTT Home Connect Oven](https://ifttt.com/hc_oven) and [IFTTT Maker Webhooks](https://ifttt.com/maker_webhooks) services. This can be triggered from Siri via the [Shortcuts](https://support.apple.com/en-gb/guide/shortcuts/welcome/ios) app, or from HomeKit using [homebridge-ifttt](https://www.npmjs.com/package/homebridge-ifttt).

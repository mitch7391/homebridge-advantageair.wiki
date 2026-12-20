# Native v4 Configuration Guide

The native Advantage Air plugin automatically discovers compatible air conditioning and MyPlace accessories from your configured Advantage Air controllers.

Most installations require only the controller's IP address. Additional settings allow you to customise how your accessories appear and operate in Apple Home.

If you are migrating from the legacy Cmd4 Advantage Air plugin, please read the [v3 migration guide](https://github.com/mitch7391/homebridge-advantageair/blob/v4-beta/docs/v3-migration.md) before proceeding.

## Controller settings

Open the Advantage Air plugin settings in the Homebridge web interface.

<img src="https://raw.githubusercontent.com/wiki/mitch7391/homebridge-advantageair/assets/settings-general.png" alt="Complete Advantage Air Device Settings interface" width="720">

### Name

The base name used for your air conditioning accessories in Apple Home.

For example, entering `Aircon` uses that name for the main air conditioning controls. Additional air conditioning systems reported by the same controller use numbered names.

Zone names are obtained directly from the Advantage Air controller.

If you have multiple controllers, use distinct names such as Downstairs Aircon and Upstairs Aircon.

### IP Address

Enter the local IP address of your Advantage Air wall-mounted controller.

We recommend reserving this address in your router's DHCP settings to prevent it from changing.

### Port

The controller API port:

| Controller | Port |
| --- | --- |
| Most Advantage Air systems | 2025 |
| Fujitsu anywAIR | 10211 |

This is the Advantage Air controller's communication port, not the Homebridge child bridge port.

### Multiple controllers

Select **Add Controller** to configure another Advantage Air controller.

Each controller has its own settings and MyPlace Things discovery.

To remove a controller, select the × beside its tab. The removal is applied only when you save your configuration.

## Air conditioning zone settings

### Zone Control Type

Choose how your air conditioning zones appear in Apple Home.

<img src="https://raw.githubusercontent.com/wiki/mitch7391/homebridge-advantageair/assets/settings-zone-control-type.png" alt="Zone Control Type dropdown" width="850">

| Setting | Temperature-controlled zones | Percentage-controlled zones |
| --- | --- | --- |
| Switch / Light (default) | Switch | Light |
| Lights | Light | Light |
| Fans | Fan | Fan |

All three options retain normal zone On and Off control.

Percentage-controlled zones additionally provide a Brightness or Rotation Speed slider representing the damper opening percentage, not actual lighting brightness or air conditioning fan speed.

Temperature-controlled zones do not expose a damper-opening slider.

These settings change the HomeKit presentation, not the underlying Advantage Air zone functionality.

### Link Zone Temperatures

Enable this setting to display supported zone temperature readings within their corresponding zone controls instead of as separate temperature accessories.

This setting is independent of Zone Control Type and is disabled by default.

<img src="https://raw.githubusercontent.com/wiki/mitch7391/homebridge-advantageair/assets/settings-zone-options.png" alt="Linked zone temperatures, detailed debug logging and empty MyPlace Things inventory" width="850">

**Important:** Changing Zone Control Type or Link Zone Temperatures may remove affected Apple Home scenes or automation actions. Record your existing arrangements before changing these settings.

Save your configuration and restart the affected bridge to apply changes.

## MyPlace Things

Supported MyPlace accessories are discovered automatically.

Expand the **MyPlace Things** section within the appropriate controller tab to view available individual settings.

Supported devices include:

- Binary and dimmable lights.
- Garage doors and gates.
- Blinds.
- General-purpose relays.

Automatically discovered lighting accessories do not require routine configuration.

Garage doors, gates, blinds and relays have individual settings tabs where you can configure supported options.

*The MyPlace settings screenshots below use a simulated controller. Selected checkboxes illustrate example configuration choices, not recommended defaults.*

### Disable Thing

Enable **Disable Thing** to exclude an individual accessory from Apple Home and prevent its operation through this plugin when the saved configuration is applied.

This does not disable the physical equipment or prevent operation through other applications or controls. Accessory removal may be deferred if valid controller discovery is unavailable.

Other settings for that Thing are retained.

<img src="https://raw.githubusercontent.com/wiki/mitch7391/homebridge-advantageair/assets/settings-myplace-relay-disabled.png" alt="General Relay 1 with Disable Thing enabled" width="850">

If you subsequently re-enable the accessory, you may need to restore its room assignment, display preferences, scenes or automations in Apple Home.

### Invert

Enable **Invert** when the controller's reported endpoints are opposite to the required logical operation.

| Accessory | Inverted interpretation |
| --- | --- |
| Garage door or gate | Open and Closed |
| Blind | Open and Closed |
| General-purpose relay | On and Off |

Inversion reverses both commands sent to the controller and the interpretation of reported controller state.

<img src="https://raw.githubusercontent.com/wiki/mitch7391/homebridge-advantageair/assets/settings-myplace-garage.png" alt="Garage Door with Invert enabled" width="850">

Invert does not change the physical wiring or provide additional equipment feedback. Verify the intended behaviour under normal safe operating conditions.

Lighting inversion is not supported.

### Garage doors and gates

Garage doors and gates are presented using the native HomeKit Garage Door Opener service.

Open and Close commands are supported.

Independent movement, physical position and obstruction feedback are unavailable. The plugin relies on controller-reported endpoints. Keep the manufacturer's normal safety devices and operating procedures in place.

### Blinds

Blinds are presented using the native HomeKit Window Covering service.

Open and Close endpoints are supported. Intermediate percentage positioning and Stop commands are not available.

<img src="https://raw.githubusercontent.com/wiki/mitch7391/homebridge-advantageair/assets/settings-myplace-blind.png" alt="Populated MyPlace Things tabs and Bedroom Blind with default settings" width="850">

Reported endpoints do not independently establish actual blind position or movement.

### General-purpose relays

General-purpose relays are presented as generic Switch accessories with On and Off control.

<img src="https://raw.githubusercontent.com/wiki/mitch7391/homebridge-advantageair/assets/settings-myplace-relay-default.png" alt="General Relay 2 with default settings" width="850">

The plugin does not automatically determine which equipment is connected to a relay.

Actual equipment operation depends on the relay configuration and connected equipment. Controller-reported state does not provide independent physical or electrical feedback.

#### Changing relay appearance in Apple Home

You can customise how a general-purpose relay appears in Apple Home without changing the plugin configuration.

1. Open the relay accessory in Apple Home.
2. Open its accessory settings.
3. Select **Display As**.
4. Choose an available presentation, such as Light or Fan.

*Simulator-backed examples:*

<p align="left">
  <img src="https://raw.githubusercontent.com/wiki/mitch7391/homebridge-advantageair/assets/myplace-relay-light-settings.png" alt="General Relay 1 displayed as a Light" height="610">
  <img src="https://raw.githubusercontent.com/wiki/mitch7391/homebridge-advantageair/assets/myplace-relay-fan-settings.png" alt="General Relay 2 displayed as a Fan" height="610">
</p>

This changes the appearance of the accessory in Apple Home only. The underlying control remains binary On and Off.

Displaying a relay as a light does not add brightness control. Displaying it as a fan does not add speed control.

## MyPlace discovery troubleshooting

MyPlace discovery uses the saved controller connection settings.

If you have just added a controller or changed its IP address or port, save the configuration and reopen Settings before expecting discovery results for that connection.

You may encounter the following messages:

| Message | Meaning |
| --- | --- |
| Loading Things... | Discovery is in progress. |
| No Things found. | The controller returned an empty Things inventory. |
| No Things reported. Saved settings are retained. | The controller did not report a Things collection. |
| Things are unavailable. Saved settings are retained. | Discovery could not obtain usable controller data. |
| Some Things could not be identified. Saved settings are retained. | Some controller records could not be interpreted reliably. |
| Lights are automatically discovered and require no configuration. | Supported lights have been discovered and require no individual settings. |

The earlier zone options screenshot shows the No Things found message. If you have an air conditioning-only system, an empty or absent Things inventory may be entirely normal.

Discovery warnings may also appear for unsupported devices, ambiguous records, incompatible saved settings or invalid controller values.

The plugin preserves existing saved exceptions when discovery is unavailable. Missing discovery results do not automatically remove accessories or erase their settings.

## Detailed debug logging

Enable **Detailed debug logging** within an individual controller's settings when investigating unexpected behaviour.

Alternatively, enable **Detailed debug logging for all controllers** at the bottom of the Settings UI.

The global setting does not erase your individual controller preferences.

Homebridge Debug Mode is not required.

Detailed logging provides additional controller communication, request timing and command confirmation information. It is normally unnecessary during everyday operation.

Disable detailed logging once troubleshooting is complete.

## Saving your configuration

Changes made within the Settings UI remain part of the configuration draft until you select **Save**.

Closing Settings without saving discards unapplied changes.

Restart the affected Homebridge child bridge, or Homebridge itself if applicable, to apply configuration changes.

Discovery does not independently save configuration or send equipment control commands.

## Further information

- [Native v4 beta testing and hardware feedback](https://github.com/mitch7391/homebridge-advantageair/blob/v4-beta/docs/beta1-testing.md).
- [Migrating from legacy v3](https://github.com/mitch7391/homebridge-advantageair/blob/v4-beta/docs/v3-migration.md).
- [MyPlace Things technical documentation](https://github.com/mitch7391/homebridge-advantageair/blob/v4-beta/docs/myplace-things-discovery.md).
- [Advantage Air API notes](https://github.com/mitch7391/homebridge-advantageair/blob/v4-beta/docs/advantage-air-api.md).
- [Logging and diagnostics](https://github.com/mitch7391/homebridge-advantageair/blob/v4-beta/docs/diagnostics.md).
- [GitHub Discussions](https://github.com/mitch7391/homebridge-advantageair/discussions) and [Issues](https://github.com/mitch7391/homebridge-advantageair/issues).

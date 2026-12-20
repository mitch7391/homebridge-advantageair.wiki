
# Homebridge Advantage Air

<p align="center">
  <img src="https://raw.githubusercontent.com/mitch7391/homebridge-cmd4-AdvantageAir/cf14130ad31acd676c963b304d8943565a617eb2/assets/settings-header.png" alt="Homebridge Advantage Air" width="640">
</p>

<p align="center">
  <strong>The original Homebridge integration for Advantage Air systems.</strong>
</p>

Welcome to the **Homebridge Advantage Air Wiki!**

This Wiki provides information, guides and resources for integrating compatible Advantage Air air conditioning systems and MyPlace lighting into Apple Home.

Native v4 is a standalone Homebridge plugin, with automatic accessory discovery and no requirement for Cmd4, shell scripts or the original Config Creator.

> [!IMPORTANT]
> **Native v4 is available on npm as a beta.** It is a separate plugin from the legacy v3 Cmd4 integration. Please review the testing and backup guidance before installing.

## Getting Started

New to Homebridge Advantage Air? Start here:

- **[Installation & Beta Testing](https://github.com/mitch7391/homebridge-cmd4-AdvantageAir/blob/master/docs/beta1-testing.md)** - Installation preparation, compatibility, testing and backup precautions.
- **[Native v4 Configuration Guide](https://github.com/mitch7391/homebridge-advantageair/wiki/Native-v4-Configuration-Guide)**
- **[Migrating from v3](https://github.com/mitch7391/homebridge-cmd4-AdvantageAir/blob/master/docs/v3-migration.md)** - Moving from the original Cmd4 integration while preserving your existing setup.
- **[Main Project README](https://github.com/mitch7391/homebridge-cmd4-AdvantageAir)** - Supported features, screenshots and a quick installation overview.

## Supported Features

Native v4 Beta 1 includes:

- Air conditioning thermostat with linked fan-speed control
- Separate ventilation and dry-mode controls
- Temperature-sensor and sensorless percentage-zone configurations
- MyZone selection on compatible systems
- Native air conditioning countdown timer
- Individual MyPlace relay and dimmer lights

Compatibility across different controllers, firmware versions and physical MyPlace devices is still being confirmed. Please share your experiences to help expand our verified compatibility information.

## Troubleshooting & Support

Having trouble, or looking for advice?

- **[GitHub Discussions](https://github.com/mitch7391/homebridge-cmd4-AdvantageAir/discussions)** - Ask questions, exchange ideas and help other users.
- **[Beta Testing & Feedback](https://github.com/mitch7391/homebridge-cmd4-AdvantageAir/discussions)** - Share successful installations, compatibility reports and testing experiences.
- **[Diagnostics & Logging](https://github.com/mitch7391/homebridge-cmd4-AdvantageAir/blob/master/docs/diagnostics.md)** - Understand plugin logs and troubleshoot controller communication.
- **[GitHub Issues](https://github.com/mitch7391/homebridge-cmd4-AdvantageAir/issues)** - Report reproducible bugs and technical problems.

Please remove IP addresses, credentials, pairing codes and other private information before sharing logs or screenshots.

## Legacy v3 Documentation

Still using the original Cmd4-based plugin? We've preserved the historical documentation for you.

- **[Legacy v3 Overview](https://github.com/mitch7391/homebridge-cmd4-AdvantageAir/wiki/Legacy-v3-Overview)** - Original supported systems, accessories and limitations.
- **[Config Creation](https://github.com/mitch7391/homebridge-cmd4-AdvantageAir/wiki/Config-Creation)** - Original Cmd4 configuration instructions and Config Creator guide.
- **[v3-maintenance Branch](https://github.com/mitch7391/homebridge-cmd4-AdvantageAir/tree/v3-maintenance)** - Preserved v3 source code and history.

Native v4 and legacy v3 are separate packages. Installing native v4 does not automatically migrate existing Apple Home accessories, rooms or automations.

---

*Homebridge Advantage Air is an independent community project and is not affiliated with or endorsed by Advantage Air. It is developed and maintained in spare time, with community contributions and feedback always appreciated.*

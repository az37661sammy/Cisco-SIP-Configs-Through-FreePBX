
## Available Configurations

| Configuration File | Status | Description |
|---|---|---|
| `SEP000000000000.cnf-1.xml` | Recommended | Primary configuration template for Cisco Enterprise SIP phones. |
| `SEP000000000000.cnf-2.xml` | Experimental | Alternative configuration template. Registration has not been verified. |

> [!WARNING]
> Configuration 2 is experimental and is not recommended for production use.

### Configuration 2 — Known Issues

Configuration 2 was tested on November 27, 2026, with the following environment:

- Phone: Cisco 8861 Enterprise
- Firmware: sip88xx.14-4-1-0201-225
- FreePBX: 17.0.33.4
- Asterisk: 22.10.1
- SIP Driver: PJSIP

### Test Results

- Network connectivity: Passed
- HTTP provisioning: Passed
- XML configuration download: Passed
- SIP registration: Failed

The phone remained on the "Phone is registering" screen despite successfully downloading its XML configuration.

Restoring the original working XML configuration resolved the registration issue immediately.

The exact cause remains undetermined. Configuration 2 is retained for further development, testing, and community contributions.

Users are encouraged to use Configuration 1 as their starting point. Compatibility across all Cisco Enterprise phone models has not been verified.

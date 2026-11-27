
# Cisco SIP Configs Through FreePBX

Cisco Enterprise IP Phone SIP XML configuration templates for registering Cisco phones with FreePBX and Asterisk without requiring Cisco Unified Communications Manager (CUCM).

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

**Only one XML configuration is required per phone. Do not use both configurations on the same phone.**

## Configuration Photos

| Configuration 1 (Recommended) | Configuration 2 (Experimental) |
| :---: | :---: |
| <img src="IMG_6705.jpeg" width="350"> | <img src="IMG_3311.jpg" width="350"> |
| Primary configuration showing the phone's home screen. | Experimental configuration showing the phone's applications menu during registration. |

The photos are provided as visual examples. The appearance may vary depending on your Cisco phone model and installed firmware.

## Requirements

- Cisco IP phone running compatible Enterprise SIP firmware.
- FreePBX or Asterisk server.
- Configured SIP extension.
- TFTP server.
- Network connectivity between the phone and PBX.

## Step 1 - Download a Configuration

- [Configuration 1 - Recommended](SEP000000000000.cnf-1.xml)
- [Configuration 2 - Experimental](SEP000000000000.cnf-2.xml)

## Step 2 - Find Your Phone's MAC Address

The MAC address can typically be found on the label on the back of your Cisco IP phone.

Rename your selected XML configuration using the following format:

`SEP000000000000.cnf.xml`

Replace `000000000000` with your phone's actual 12-character MAC address, using uppercase letters and no spaces, colons, or hyphens.

Example:

MAC Address: `00:11:22:AA:BB:CC`

Filename: `SEP001122AABBCC.cnf.xml`

Make sure to remove the `-1` or `-2` suffix from the selected XML filename.

## Step 3 - Edit the XML Configuration

Open the XML file using a text editor and replace the following placeholders:

| Placeholder | Description |
|---|---|
| PBX_SERVER | FreePBX server IP address or hostname |
| EXTENSION | Your SIP extension number |
| SIP_PASSWORD | Your SIP extension password |
| TIMEZONE | Your preferred Cisco-supported time zone |
| SSH_PASSWORD | Your custom phone SSH password, if present |

Change the `phoneLabel` value to match your Cisco phone model if necessary.

For Configuration 1, verify that the `loadInformation` value matches the appropriate Enterprise SIP firmware for your Cisco phone model.

### Time Zone Examples

- Arizona: US Mountain Standard Time
- Central: Central Standard/Daylight Time
- Eastern: Eastern Standard/Daylight Time
- Pacific: Pacific Standard/Daylight Time

## Step 4 - Provision Your Cisco Phone

1. Save your customized XML file.
2. Place the XML file in your TFTP server directory.
3. Provide any additional required files, including dialplan.xml.
4. Configure your Cisco phone to use your TFTP server.
5. Restart your Cisco phone.
6. Wait for the phone to download its configuration and register with FreePBX.
7. Test incoming calls, outgoing calls, and two-way audio.

## Troubleshooting

If your phone remains on "Phone is registering":

- Verify the PBX server address.
- Verify your SIP extension and password.
- Check the XML filename and MAC address.
- Verify TFTP server connectivity.
- Check SIP transport and port settings.
- Verify that your phone is running compatible Enterprise SIP firmware.
- Verify that you are using Configuration 1, the recommended XML configuration.

Configuration 2 should only be used for experimental testing and troubleshooting.

## Security

Never upload XML configurations containing actual SIP passwords or other private credentials to a public repository.

Do not expose your TFTP server, SSH service, or phone administration interfaces directly to the public internet.

## Compatibility

These configurations are intended for Cisco Enterprise SIP phones.

Configuration 1 is the primary recommended configuration and is based on a successfully tested Cisco 8861 Enterprise SIP configuration.

Configuration 2 is provided for experimental testing and further development.

Compatibility may vary depending on the Cisco phone model and firmware version. Not every Cisco Enterprise phone model has been tested.

These are XML configuration templates, not firmware files.

## Disclaimer

This is an independent community project and is not affiliated with Cisco or Sangoma.

## Contributions

Suggestions, improvements, troubleshooting information, and additional Cisco Enterprise SIP phone configurations are welcome.

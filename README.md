# Cisco SIP Configs Through FreePBX

Cisco Enterprise IP Phone SIP XML configuration templates for registering Cisco phones with FreePBX and Asterisk without requiring Cisco Unified Communications Manager (CUCM).

## Available XML Configurations

| Configuration | Filename | Description |
|---|---|---|
| Configuration 1 (Recommended) | SEP000000000000.cnf-1.xml | Primary configuration for compatible Cisco Enterprise SIP phones. Includes vendor configuration settings and disables SSH. |
| Configuration 2 (Alternative) | SEP000000000000.cnf-2.xml | Alternative configuration with SSH enabled. |

**Configuration 1 is the recommended configuration to try first.**

If Configuration 1 does not work with your Cisco phone, try Configuration 2.

**Only one XML configuration is required per phone. Do not use both configurations on the same phone.**

## Configuration Photos

| Configuration 1 (Recommended) | Configuration 2 (Alternative) |
| :---: | :---: |
| <img src="IMG_6705.jpeg" width="350"> | <img src="IMG_3311.jpg" width="350"> |
| Primary configuration showing the phone's home screen. | Alternative configuration showing the phone's applications menu during registration. |

The photos are provided as visual examples. The appearance may vary depending on your Cisco phone model and installed firmware.

## Requirements

- Cisco IP phone running compatible Enterprise SIP firmware.
- FreePBX or Asterisk server.
- Configured SIP extension.
- TFTP server.
- Network connectivity between the phone and PBX.

## Step 1 - Download a Configuration

- [Configuration 1 - Recommended](SEP000000000000.cnf-1.xml)
- [Configuration 2 - Alternative](SEP000000000000.cnf-2.xml)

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

Change the `phoneLabel` value to match your Cisco phone model if necessary.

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
- Try the alternative XML configuration.

## Security

Never upload XML configurations containing actual SIP passwords or other private credentials to a public repository.

Do not expose your TFTP server, SSH service, or phone administration interfaces directly to the public internet.

## Compatibility

These configurations are intended for Cisco Enterprise SIP phones.

Configuration 1 is the primary recommended configuration. Configuration 2 is provided as an alternative.

Compatibility may vary depending on the Cisco phone model and firmware version. Not every Cisco Enterprise phone model has been tested.

These are XML configuration templates, not firmware files.

## Disclaimer

This is an independent community project and is not affiliated with Cisco or Sangoma.

## Contributions

Suggestions, improvements, troubleshooting information, and additional Cisco Enterprise SIP phone configurations are welcome.

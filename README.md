# Pushover Advanced

[![GitHub Release](https://img.shields.io/github/release/ploufs/pushover-advanced.svg?style=flat-square)](https://github.com/ploufs/pushover-advanced/releases)
[![GitHub Activity](https://img.shields.io/github/commit-activity/y/ploufs/pushover-advanced.svg?style=flat-square)](https://github.com/ploufs/pushover-advanced/commits/main)
[![License](https://img.shields.io/github/license/ploufs/pushover-advanced.svg?style=flat-square)](LICENSE)

A Home Assistant custom component for advanced Pushover notifications with AES-256-CBC encryption support.

## Features

🔔 **Send Pushover notifications** from Home Assistant  
🔐 **End-to-end encryption** with AES-256-CBC and HMAC-SHA256  
📎 **File attachments** support with path whitelisting  
🎨 **Rich formatting** with HTML support  
⏰ **Priority levels** and retry/expiration controls  
🔊 **Sound customization** and timestamp support  
🎯 **Multi-device targeting** with device filtering

## Installation

### Prerequisites

- Home Assistant 2023.1 or later
- Python 3.10 or higher

### Installation Steps

1. **Clone the repository** into your Home Assistant custom_components directory:
   ```bash
   git clone https://github.com/ploufs/pushover-advanced.git ~/.homeassistant/custom_components/pushover-advanced
   ```

2. **Restart Home Assistant** to load the component

3. **Configure** the component (see Configuration section below)

## Configuration

### Basic Setup

Add to your `configuration.yaml`:

```yaml
notify:
  - platform: pushover-advanced
    api_key: YOUR_PUSHOVER_API_KEY
    user_key: YOUR_PUSHOVER_USER_KEY
```

### Advanced Configuration

```yaml
notify:
  - platform: pushover-advanced
    api_key: YOUR_PUSHOVER_API_KEY
    user_key: YOUR_PUSHOVER_USER_KEY
    name: Pushover Advanced
```

### Service Call with Parameters

```yaml
service: notify.pushover_advanced
data:
  title: "Notification Title"
  message: "This is your message"
  target:
    - device_name_1
    - device_name_2
  data:
    url: "https://example.com"
    url_title: "Click here"
    priority: 1
    retry: 300
    expire: 3600
    ttl: 3600
    sound: pushover
    html: 1
    callback_url: "https://callback.example.com"
    timestamp: 1234567890
    attachment: "/config/images/notification.jpg"
    encrypted_key: "your_hex_encoded_encryption_key"
```

## Available Parameters

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `title` | string | Notification title | "Alert" |
| `message` | string | Notification message body | "Something happened" |
| `target` | list | Device names to target | `["phone", "tablet"]` |
| `url` | string | URL to include in notification | "https://example.com" |
| `url_title` | string | Title for the URL | "Open Website" |
| `priority` | int | Priority level (-2 to 2) | `1` |
| `retry` | int | Retry interval in seconds (min 300) | `300` |
| `expire` | int | Expiration time in seconds (max 10800) | `3600` |
| `ttl` | int | Time to live in seconds | `3600` |
| `sound` | string | Sound to play | "pushover" |
| `html` | boolean | Enable HTML formatting | `true` |
| `callback_url` | string | Callback URL for acknowledgments | "https://callback.example.com" |
| `timestamp` | int | Unix timestamp | `1234567890` |
| `attachment` | string | Path to image file | "/config/images/pic.jpg" |
| `encrypted_key` | string | Hex-encoded AES-256 key for encryption | "a1b2c3d4..." |

## Encryption

### Generating an Encryption Key

Generate a 256-bit (32-byte) hex-encoded key:

```python
import os
import binascii

key = os.urandom(32)
hex_key = binascii.hexlify(key).decode()
print(hex_key)
```

### Using Encryption

When you provide an `encrypted_key` parameter, both the message and title are automatically encrypted using AES-256-CBC with:
- GZIP compression (level 9)
- PKCS7 padding
- HMAC-SHA256 authentication

```yaml
service: notify.pushover_advanced
data:
  title: "Secret Alert"
  message: "Encrypted message content"
  data:
    encrypted_key: "a1b2c3d4e5f6... (32 bytes hex encoded)"
```

### Encryption Flow

1. Compress the message with GZIP
2. Apply PKCS7 padding
3. Encrypt with AES-256-CBC
4. Generate HMAC-SHA256 signature
5. Concatenate: IV + Ciphertext + HMAC
6. Base64 encode the final result

## File Attachments

Attachments are only allowed from whitelisted paths in Home Assistant. The component will:

1. Check if the path is whitelisted by Home Assistant
2. Open and read the file
3. Send it to Pushover API
4. Skip attachment if path is not allowed or file cannot be read

```yaml
service: notify.pushover_advanced
data:
  title: "Alert with Image"
  message: "Check this image"
  data:
    attachment: "/config/images/alert.jpg"
```

## Supported Architectures

- amd64
- aarch64
- armv7
- armhf

## Examples

### Simple Notification

```yaml
service: notify.pushover_advanced
data:
  title: "Home Assistant"
  message: "All systems operational"
```

### High Priority Alert

```yaml
service: notify.pushover_advanced
data:
  title: "Critical Alert"
  message: "Security system triggered"
  data:
    priority: 2
    retry: 60
    expire: 300
    sound: siren
```

### Notification with Rich Content

```yaml
service: notify.pushover_advanced
data:
  title: "Weather Update"
  message: "<b>Temperature:</b> 25°C<br/><b>Condition:</b> Sunny"
  data:
    html: 1
    url: "https://weather.example.com"
    url_title: "View Full Forecast"
```

### Encrypted Notification

```yaml
service: notify.pushover_advanced
data:
  title: "Secure Message"
  message: "This message is encrypted end-to-end"
  data:
    encrypted_key: "your_256bit_hex_key_here"
```

## Troubleshooting

### Attachment not sending

- Verify the path is whitelisted in Home Assistant config
- Check file permissions and accessibility
- Ensure the file exists at the specified path

### Encryption issues

- Ensure `encrypted_key` is a valid 32-byte hex-encoded string (64 hex characters)
- Check that both message and title are within reasonable size limits

### API errors

- Verify your `api_key` and `user_key` are correct
- Check Pushover service status at https://status.pushover.net
- Review error message in Home Assistant logs

### File handle leaks

The component opens files for attachments. Ensure Home Assistant has proper file permissions and cleanup is happening correctly.

## Useful Links

- [Pushover API Documentation](https://pushover.net/api)
- [Home Assistant Notify Component](https://www.home-assistant.io/integrations/notify/)
- [Home Assistant Custom Components](https://developers.home-assistant.io/docs/creating_component_index/)

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Support

If you encounter any issues, please [open an issue](https://github.com/ploufs/pushover-advanced/issues) on GitHub.

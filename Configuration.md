Viscosity OTP uses macOS preferences (`defaults`) to map each VPN connection to a shell command that fetches the OTP code.

## Adding a Connection

```bash
defaults write net.skycmd.viscosity-otp "<connection-name>" "<otp-command>"
```

- **`<connection-name>`** — the name of your VPN connection exactly as it appears in Viscosity (case-sensitive)
- **`<otp-command>`** — a shell command that outputs your OTP code to stdout

### Example

```bash
defaults write net.skycmd.viscosity-otp "My Work VPN" "/usr/local/bin/op item get abc123 --otp"
```

See [[Providers]] for commands for specific OTP tools.

## Viewing Configuration

To see all configured connections:

```bash
defaults read net.skycmd.viscosity-otp
```

To see the command for a specific connection:

```bash
defaults read net.skycmd.viscosity-otp "<connection-name>"
```

## Removing a Connection

```bash
defaults delete net.skycmd.viscosity-otp "<connection-name>"
```

## Removing All Configuration

```bash
defaults delete net.skycmd.viscosity-otp
```

## Testing a Command

Before connecting, verify your OTP command works by running it directly:

```bash
defaults read net.skycmd.viscosity-otp "<connection-name>" | sh
```

This should output a 6-digit OTP code. If it doesn't, fix the command before connecting.

## Multiple Connections

Each connection has its own command. You can use different providers for different connections:

```bash
defaults write net.skycmd.viscosity-otp "Work VPN" "/usr/local/bin/op item get abc123 --otp"
defaults write net.skycmd.viscosity-otp "Client VPN" "/usr/local/bin/bw get totp my-client-vpn"
```

All connections share the same `BeforeConnect.applescript` — the script reads the connection name from Viscosity at runtime and looks up the appropriate command.

## Where Is the Config Stored?

Configuration is stored in a standard macOS preferences plist:

```bash
~/Library/Preferences/net.skycmd.viscosity-otp.plist
```

You can also edit this file directly with a plist editor, but using `defaults` is recommended.

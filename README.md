# ELM 327 Rust

Emulator of ELM 327 interface in Rust.

Related projects: 

[OBD Lab](https://github.com/rafal-mi/obd-lab/blob/main/README.md)

[Automotive ECU in Rust](https://github.com/rafal-mi/automotive-ecu-rust/tree/main)


## Linux laboratory setup (Ubuntu 26.04)

This setup was tested with Ubuntu 26.04, BlueZ 5.85 and an Android phone running OBD Lab. The Focus 2007 profile replays selected diagnostic responses; it is not yet connected to an independent CAN ECU.

### 1. Install prerequisites

Install Rust using [rustup](https://rustup.rs/) and install the Linux packages:

```sh
sudo apt update
sudo apt install bluez libbluetooth-dev can-utils iproute2 build-essential
rustc --version
cargo --version
bluetoothctl --version
git clone https://github.com/rafal-mi/elm327-rust.git
cd elm327-rust
cargo test
```

The CAN utilities are preparation for later SocketCAN integration.

### 2. Verify the emulator without Bluetooth

```sh
printf 'ATZ\rATI\rATDP\rATDPN\r0100\r0120\r' | cargo run -- --profile focus-2007 | cat -v
```

Expected output (the prompt is not followed by a newline):

```text
ELM327 v2.3^M^M>ELM327 v2.3^M^M>ISO 15765-4 (CAN 11/500) SIMULATED^M^M>A6^M^M>41 00 98 3B 00 11^M^M>41 20 A0 00 00 00^M^M>
```

Commands are terminated by carriage return (CR, byte 0x0D), not line feed. Ordinary terminal Enter may therefore not work in stdin mode.

### 3. Enable legacy SDP registration

Inspect the Bluetooth service:

```sh
systemctl status bluetooth
systemctl cat bluetooth.service
sdptool browse local
```

On the tested installation, the last command initially failed because the legacy SDP socket was unavailable. If it already works, skip the compatibility override. Only change system services on a machine you are authorized to administer.

```sh
sudo systemctl edit bluetooth.service
```

Insert the following in the editable portion of the override, above the comment indicating that subsequent edits are discarded:

```ini
[Service]
ExecStart=
ExecStart=/usr/libexec/bluetooth/bluetoothd --compat
```

The executable path above is the one observed on Ubuntu 26.04; check the original service definition on other distributions and preserve any necessary existing arguments. The empty ExecStart resets the original command. The override preserves the other service settings.

```sh
sudo systemctl daemon-reload
sudo systemctl restart bluetooth.service
sudo sdptool add --channel=1 SP
sdptool browse local
```

Verify that the SDP record advertises Serial Port (UUID 0x1101), RFCOMM (0x0003), channel 1. SDP advertisement and the RFCOMM listening socket are separate: the former enables service discovery, while the latter is created by the Rust process.

### 4. Pair the Android phone

Run `bluetoothctl` and enter:

```text
power on
agent on
default-agent
pairable on
discoverable on
```

On Android, open Bluetooth settings, select the Linux computer and confirm the matching passkey on both devices. Verify pairing using `devices Paired` in bluetoothctl (or `info <phone-address>`). After pairing, disable discovery and pairing:

```text
discoverable off
pairable off
quit
```

### 5. Run the RFCOMM server

```sh
cargo run -- --rfcomm --profile focus-2007
```

Expected initial message:

```text
Listening on RFCOMM channel 1...
```

In OBD Lab, open **Connect adapter**, choose **Show paired devices** under Bluetooth Classic, and select the Linux computer. Grant Android Bluetooth permissions if requested. The server should report:

```text
Bluetooth client connected!
```

Open Diagnostic Console and send `ATDP`. The expected response is:

```text
ISO 15765-4 (CAN 11/500) SIMULATED
```

This exchange was verified on an Android phone connected to the external Rust emulator. It verifies the Bluetooth path, not communication with a real vehicle or an independent ECU.

### 6. Troubleshooting and persistence

- If SDP browsing fails, inspect the active service definition and Bluetooth journal (`journalctl -u bluetooth.service -b`).
- If Android cannot discover the serial service, check the SDP record and ensure the Rust server is listening on the same RFCOMM channel.
- If pairing fails, verify adapter power, the pairing agent and the phone's Bluetooth permissions.
- If stdin commands appear unanswered, verify CR termination using the printf example.
- The systemd override persists across reboot, but the manually registered SDP record does not survive a Bluetooth daemon restart. Check the record and register it again if absent; avoid duplicate registrations.
- Restart the emulator for a new session if it exits after the client disconnects.

To remove the compatibility override, remove only the override created for this setup (or remove the added ExecStart lines if the file also contains unrelated settings), reload systemd and restart Bluetooth. Do not remove unrelated administrator configuration.

### Scope

The internal OBD Lab demo mode does not require this Linux setup. This laboratory is for external Bluetooth integration testing and future SocketCAN/ECU integration.

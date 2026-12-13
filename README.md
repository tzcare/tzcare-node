# tzcare-node

IoT node that collects user alerts from a serial-connected device, decrypts them, and submits them to a Tezos smart contract.

![Device Alert](https://github.com/tzcare/tzcare-node/blob/master/device-alert.png)

## Prerequisites

- [Node.js](https://nodejs.org/) LTS (v20 or later recommended)
- npm (comes with Node.js)
- A serial device that emits AES-encrypted alert payloads
- Tezos account keys and a deployed contract address for alert storage
- For a full native install (serial / Ledger HID), you may need build tools such as `build-essential` and `libudev-dev` on Debian/Ubuntu. On modern Node, `npm ci --ignore-scripts` is enough for tests and dependency audits.

## Installation

```bash
git clone https://github.com/tzcare/tzcare-node.git
cd tzcare-node
npm install
# or, for CI / smoke testing without compiling native addons:
# npm ci --ignore-scripts
```

## Configuration

Copy `.env_sample` to `.env` and fill in the values:

```bash
cp .env_sample .env
```

| Variable | Description |
| --- | --- |
| `SERIAL_DEVICE` | Path to the serial port (e.g. `/dev/ttyUSB0`) |
| `SERIAL_SPEED` | Baud rate as a JSON number (e.g. `9600`) |
| `NODE` | Tezos node RPC URL |
| `PUBLIC_KEY` | Tezos account public key |
| `PRIVATE_KEY` | Tezos account private key |
| `PUBLIC_KEY_HASH` | Tezos account public key hash (tz1…) |
| `CONTRACT_ADDRESS` | Address of the alert smart contract |
| `AES_KEY` | AES key as a JSON array of bytes |
| `IV` | AES CBC IV as a JSON array of bytes |

Example `.env` shape (values left empty for you to fill):

```
SERIAL_DEVICE=
SERIAL_SPEED=

NODE=
PUBLIC_KEY=
PRIVATE_KEY=
PUBLIC_KEY_HASH=
CONTRACT_ADDRESS=

AES_KEY=
IV=
```

## Usage

With `.env` configured and the serial device connected:

```bash
node app.js
```

The node listens on the serial port, decrypts incoming AES-CBC payloads, and invokes the Tezos contract with the decrypted alert text.

## Tests

Run a lightweight smoke check (syntax validation of `app.js`; no serial hardware required):

```bash
npm test
```

## License

ISC © Ted NIVAN

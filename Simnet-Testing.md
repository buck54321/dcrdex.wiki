- [Simnet Harnesses](#simnet-harnesses)
  - [Start the DCR and BTC simnet harnesses](#start-the-dcr-and-btc-simnet-harnesses)
  - [Automatic mining](#automatic-mining)
- [Server (`dcrdex`) Setup](#server-dcrdex-setup)
  - [Configure dcrdex markets for simnet](#configure-dcrdex-markets-for-simnet)
  - [Prepare the PostgreSQL DB](#prepare-the-postgresql-db)
  - [Start dcrdex](#start-dcrdex)
- [Client (`dexc`) Setup](#client-dexc-setup)
  - [The wallet config files for dexc](#the-wallet-config-files-for-dexc)
  - [Start `dexc`](#start-dexc)
  - [Setup the client's via the browser interface](#setup-the-clients-via-the-browser-interface)

## Simnet Harnesses

### Start the DCR and BTC simnet harnesses

The harness are used by both server (dcrdex) and client (dexc).

From the source repository root, run each command in a separate terminal:

DCR harness terminal

```sh
./dex/testing/dcr/harness.sh
```

BTC harness terminal

```sh
./dex/testing/btc/harness.sh
```

When a harness is ready, it will be at a command prompt in a tmux session (green bar at the bottom).

![tmux harness](https://user-images.githubusercontent.com/9373513/79356467-9f740900-7f04-11ea-80d7-6473eae24411.png)

When done with a harness, use `./quit` to shutdown all the processes and tmux sessions started by the harness.

### Automatic mining

For convenience, the harnesses may continually mine blocks with the `watch` command. To generate a new Bitcoin block every 5 seconds:

```sh
~  dextest  btc  harness-ctl  $  watch -n 25 ./mine-alpha 1
```

Decred is similar, but under the `dcr` folder:

```sh
~  dextest  dcr  harness-ctl  $  watch -n 30 ./mine-alpha 1
```

## Server (`dcrdex`) Setup

### Configure dcrdex markets for simnet

`dcrdex` will start markets configured in `~/.dcrdex/markets.json`:

```json
{
    "markets": [
        {
            "base": "DCR_simnet",
            "quote": "BTC_simnet",
            "epochDuration": 6000,
            "marketBuyBuffer": 1.2
        }
    ],
    "assets": {
        "DCR_simnet": {
            "bip44symbol": "dcr",
            "network": "simnet",
            "lotSize": 100000000,
            "rateStep": 100000,
            "feeRate": 10,
            "swapConf": 1,
            "fundConf": 1,
            "configPath": "/home/dcrd/.dcrd/simnet.conf"
        },
        "BTC_simnet": {
            "bip44symbol": "btc",
            "network": "simnet",
            "lotSize": 100000,
            "rateStep": 100,
            "feeRate": 100,
            "swapConf": 1,
            "fundConf": 1,
            "configPath": "/home/bitcoin/.bitcoin/simnet.conf"
        }
    }
}
```

For the DCR config file, this might be similar to `~/dextest/dcr/alpha/w-alpha.conf` but with `username`/`password` vs `rpcuser`/`rpcpass`.

For the BTC config file, this could be `~/dextest/btc/harness-ctl/alpha.conf`.

### Prepare the PostgreSQL DB

Wipe any old PostgreSQL DB, and create a new simnet PostgreSQL DB:

```sql
DROP DATABASE dcrdex_simnet;
CREATE DATABASE dcrdex_simnet OWNER dcrdex;
```

If necessary, first create the `dcrdex` PostgreSQL user with `CREATE USER dcrdex;`

### Start dcrdex

Start `dcrdex` for simnet, with trace-level logging, a `regfeexpub` corresponding to a simnet wallet, 1 registration fee confirmation required, and the `dcrdex_simnet` PostgreSQL database created [above](#prepare-the-postgresql-db):

```sh
./dcrdex -d trace --simnet --regfeexpub \
  spubVWHTkHRefqHptAnBdNcDJMnT9w7wBPGtyv5Ji6hHsHGGXyLhgq21SakpXmjEAAQFjcwm14bgXGa23ETaskUTxgm4cqi2qbKLkaY1YdCHmtz \
  regfeeconfirms=1 --pgdbname=dcrdex_simnet
```

## Client (`dexc`) Setup

### The wallet config files for dexc

Bitcoin:

- Config file: `~/dextest/btc/harness-ctl/alpha.conf` (also applies the gamma wallet process), but you might want to create `~/.dexc/btc-simnet-w.conf` file.
- Account/wallet: "gamma"
- Wallet password: "abc"

Decred:

- Config file: `~/dextest/dcr/alpha/w-alpha.conf`, but you might want to create `~/.dexc/dcr-simnet-w.conf`.
- Account: default
- Wallet password: 123

### Start `dexc`

Clear any existing client DB files from previous setups:

```sh
rm ~/.dexc/simnet/dexc.db ~/.dexc/simnet/backup/dexc.db
```

Start `dexc` with the web UI and RPC server in simnet mode and trace level logging:

```sh
./dexc --simnet --rpc --log=trace
```

### Setup the client's via the browser interface

In a browser, navigate to <http://127.0.0.1:5758/>, and be sure JavaScript is
enabled. This should redirect to <http://127.0.0.1:5758/register.>

1. Setup the app pass.
2. Configure the DCR wallet (default, 123, /home/jon/dextest/dcr/alpha/w-alpha.conf, app pass from 1.).
3. In the next step, specify the server URL `http://localhost:7232`. Upload the TLS certificate from `~/.dcrdex/rpc.cert`.
4. Pay fee (type in app pass to authorize payment from DCR wallet).
5. If auto-mining is not setup, mine a few blocks on Decred simnet. How many depends on the `regfeeconfirms` setting used with `dcrdex.

   ```none
   ~  dextest  dcr  harness-ctl  $  ./mine-alpha 4
   ```

5. Place a couple orders that match.
6. If needed, mine a few blocks on each chain. And another few on each chain. How many depends on the `"swapConf"` values in markets.json.

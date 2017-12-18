Instructions:

#### datadir location
  - Windows: `%appdata%\B3-CoinV2\`
  - Mac: `~/Library/Application Support/B3-CoinV2` h
  - Linux: `~/.B3-CoinV2/`

### 0. Close your wallet

### 1. Backup your wallet

Copy `$datadir/wallet.dat` to a safe location

### 2. Edit your `b3coin.conf`

Make sure that your `$datadir/b3coin.conf` has no `connect=` or `addnode=` lines on it

### 3. Delete old files

- Delete the `$datadir/peers.dat` file
- [Optional] if you want to do a full resync, delete `$datadir/database`, `$datadir/txleveldn`, and `$datadir/blk0001.dat` as well

### 4. Launch your new wallet
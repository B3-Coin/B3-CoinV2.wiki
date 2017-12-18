# Instructions

#### datadir location
  - Windows: `%appdata%\B3-CoinV2\`
  - Mac: `~/Library/Application Support/B3-CoinV2`
  - Linux: `~/.B3-CoinV2/`

### 0. Close your old wallet

### 1. Backup your wallet

Copy `$datadir/wallet.dat` to a safe location

### 2. Edit your `b3coin.conf`

Make sure that your `$datadir/b3coin.conf` has no `connect=` or `addnode=` lines on it

### 3. Delete old files

- Delete the `$datadir/peers.dat` file
- [Optional] if you want to do a full resync, delete `$datadir/database`, `$datadir/txleveldb`, and `$datadir/blk0001.dat` as well

### 4. Launch your new wallet

### 5. For FN Owners

Please ensure you run `fundamentalnode start` to start your FN after wallet syncs

FAQs:
Q. Why does my wallet show "out of sync" when I have peers/connections?
A. The wallet when it loads always shows "out of sync".  If there are no new blocks, then it will stay in this state regardless of number of connections until a new block is found.  Check B3 Block Explorer to validate the next block and after you see it -- your wallet should go to sync.  Link: https://chainz.cryptoid.info/b3/

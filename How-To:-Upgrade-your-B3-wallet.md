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

Q. I upgraded wallet on my FN (Fundamental Node) and the 1 FN coin has disappeared.  I can't find it in Coin Control.  Where did it go?
A. To avoid FN owners from accidentally sending/spending the 1 FN coin, we implemented an unspent/hidden feature for this coin to avoid it from showing up as spendable.  Your wallet will still function as FN but that coin is now not in danger of being spent/destroyed.

Q. How is FN burn in this wallet different than previous wallets?
A. Due to a virtual swap, both B3 or kB3 are units of currency in the new B3 wallet.  You can change the display of B3 or kB3 to your preference in Preferences -> Display (Mac) or Settings -> Options -> Display (Windows).  If your display is in B3 then you can still send 25000001 B3 coins to burn (buy) an FN or you can send 25000.001 kB3 coins to burn (buy) an FN.


## General 

#### _Where can I download the wallet for B3 Coin?_
> You can always find the latest stable release at https://github.com/B3-Coin/B3-CoinV2/releases/latest

#### _Is there a website for B3 Coin?_
> Yes, you can find it at http://www.b3coin.io/

#### _Is there a community chat?_
> Yes, you can join our discord by clicking [here](https://discord.gg/ARpuv79)

#### _Where can I see the explorer?_
> You can view the explorer at https://chainz.cryptoid.info/b3/

#### _Where can I buy B3 Coin?_
> CoinExchange - https://www.coinexchange.io

## Wallet

#### _Why does my wallet show "out of sync" when I have peers/connections?_
>The wallet when it loads always shows "out of sync".  If there are no new blocks, then it will stay in this state regardless of number of connections until a new block is found.  Check B3 Block Explorer to validate the next block and after you see it -- your wallet should go to sync.  Link: https://chainz.cryptoid.info/b3/

#### _Why does the blockchain show that coins are going to a different wallet than mine?_
>These addresses you might see are called "change addresses". One wallet may have many changes addresses. You can check which change addresses belong to you by running "listaddressgroupings" in the wallet console.

See this helpful video: https://www.youtube.com/watch?v=n7Omnmb6AoM

## Fundamental Node

#### _I upgraded wallet on my FN (Fundamental Node) and the 1 FN coin has disappeared.  I can't find it in Coin Control.  Where did it go?_
> To avoid FN owners from accidentally sending/spending the 1 FN coin, we implemented an unspent/hidden feature for this coin to avoid it from showing up as spendable.  Your wallet will still function as FN but that coin is now no longer in danger of being spent/destroyed.  Please note that the FN 1 coin is hidden but can still stake and therefore it is CRITICAL you do not enable staking on your FN wallet (keep staking=0 in your b3coin.conf as instructed during the setup process).

#### _How is FN burn in this wallet different than previous wallets?_
>Due to a virtual swap, both B3 or kB3 are units of currency in the new B3 wallet.  You can change the display of B3 or kB3 to your preference in Preferences -> Display (Mac) or Settings -> Options -> Display (Windows).  You have 2 options:  
>1. Send 25000001 **B3** coins to burn (buy) an FN
>2. Send 25000.001 **kB3** coins to burn (buy) an FN.
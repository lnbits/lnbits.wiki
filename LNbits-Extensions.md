
![photo_2023-02-23_23-51-23](https://user-images.githubusercontent.com/63317640/221048729-50f91506-0e04-4843-9e07-924092c0b206.jpg)

Installable Extensions and their decentralization came to life thanks to incredible [motorina0](https://github.com/motorina0).
Like WordPress, we will maintain a vetted collection of extensions, but each user is also free to install existing 3rd party ones - and to [create own LNbits extensions](https://github.com/lnbits/lnbits/wiki/LNbits-Documentation#developing-with-lnbits). The extension manifest is on a public repo anyone can submit to. 
Each extension is from now on pulled from its own repo when you install them explicitely (rather than all being packaged into LNbits core), for a slim and more secure LNbits 💪🚀 [All vetted extensions](https://github.com/lnbits/lnbits-extensions) are verified by a hash checksum 🍻 

Please note that any other extension you find on the wild west of the internet might not only not work but could also include malicious content as well. Dont trust - verify! Please report to the [LNbits Telegram Group](https://t.me/lnbits) if you experience smth suspicious.

## Install Extensions

The LNbits Admin UI lets you change LNbits settings via the LNbits frontend. It is disabled by default and the first time you set the enviroment variable LNBITS_ADMIN_UI=true in the .env the settings are initialized and saved to the database and will be used (as long the UI is enabled). From there on the settings from the database instead those of the .env file are used. If you want to return to those settings you can just set LNBITS_ADMIN_UI=false and restart LNbits to take the .env again. 
On restart of LNbits you will find the link to the superuser-AdminUI in your terminal. Save if good and never share it.
When the AdminUI is opened we can move on.

Demo video [how to install and activate a new extension](https://github.com/lnbits/lnbits/blob/main/docs/guide/extension-install.md) or [read here](https://github.com/lnbits/lnbits/blob/main/docs/guide/extension-install.md#install-new-extension).

Each vetted extension gets a [video tutorial done from Ben](https://www.youtube.com/@lnbits9178/videos) when it is verified. By time being some may look different and might even have more features you will find described in detail in the repo of the extension. 
Also there is an [in-depth video presentation of the most famous LNbits extensions](https://youtu.be/ZTjFalYeOlA).

## Update extension

To update an already installed extension, you practically just have to re-install the extension, without even need to restart the LNbits instance.

<details><summary>Example how to update the new LNURL-pay extension</summary>

The LNbits team released a new version of the LNURL-pay extension. Now this extension will contain the option to create a Lightning Address for each LNURL-pay code. In this way will be very easy to have and manage multiple LN addresses on your same domain where your LNbits is installed.

### How to update
If you already have your own LNbits instance (you should), in just few seconds can be done, without even restarting the whole LNbits.

With the separate setup of LNbits core from all the extensions, now you just have to update the extension you want and done, no need for anything else.

- Open your LNbits instance as super admin, not a regular user. If you still didn't saved the bookmark with your admin session, go to your LNbits console logs and check it there, it is indicated with the userid necessary. Use that link to manage it.
- Go to "Mange extensions", and click on "ALL", search for LNURL-p, then click on "Manage".
- Open the details of the extension and click on version 0.2.1, then click "Install". Done!

[![lnurl-p-1.jpg](https://i.postimg.cc/fTwDWD17/lnurl-p-1.jpg)](https://postimg.cc/xqFWtDfq)

- Now go and open that extension from the left panel, LNURL-p.
- If you already had created some LNURL-p, you can click on edit and just add a LN Address to each.
- If you didn't have created any LNURL-p then when you create one you will see now the field to insert a alias for a new LN address @ your-domain.com

[![lnurl-p-ln-address.jpg](https://i.postimg.cc/rsQQc1tr/lnurl-p-ln-address.jpg)](https://postimg.cc/tnnhNVkq)

- set all the otehr details as you wish for your LNURL-p and done, now you can receive sats to your newly created LN address.

Also now in the received payment details (click on the green arrow for the payment) you will see that if was used the LN address, it is indicated in those details.

[![lnurl-details.jpg](https://i.postimg.cc/zDwq1V2X/lnurl-details.jpg)](https://postimg.cc/3WwsXJHP)

Another aspect: you can have as many LN addresses you want, but all of them will be under your hosted domain where your LNbits instance you have it installed.

</details>

## Extensions new repo

You will find all vetted extensions in the superupser´s interface. However, since each extension has its own repo you might want to check out their code, readme or their release notes before installing them.

LNbits works based on the Lightning Network and is a big driver of the LNURL protocol. LNURL-requests are valid in two forms: either as https:// clearnet link (no self-signed certificates allowed) or as http:// v2/v3 onion link. To offer LNbits services like LNURLp/w QR codes or NFC Cards, that can be used in the wild, you will for some extensions need to open LNbits to clearnet (https) to unleash their potential.

- [Bleskomat](https://github.com/lnbits/bleskomat) - Connect one or more Bleskomat ATMs to LNbits wallet accounts
- [BoltCard](https://github.com/lnbits/boltcards) - Link a BoltCard (or other compatible NXP NTAG device) with a LNbits instance
- [BoltzSwap](https://github.com/lnbits/boltz-extension) - Make swaps LN <-> onchain with Boltz Exchange
- [Cashu](https://github.com/lnbits/cashu) - Create ecash mint for pegging in/out of ecash
- [Diagon Alley](https://github.com/lnbits/Diagon-Alley) - Decentralised Shop-in-Shop system
- [Deezy Swap](https://github.com/lnbits/deezy) - Make swaps LN <-> onchain with Deezy Swap
- [Discord Bot](https://github.com/lnbits/discordbot) - Provide LNbits wallets for all your Discord users
- [DJ Livestream](https://github.com/lnbits/livestream-extension) - DJs receive tips live and split with a producer
- [Events](https://github.com/lnbits/events) - Sell and register event tickets
- [Gerty](https://github.com/lnbits/gerty) - Use this extension for your Gerty gadgets
- [Hivemind](https://github.com/lnbits/hivemind) - Peer-to-Peer Oracle Protocol which absorbs accurate data into a blockchain so that Bitcoin-users can speculate in on-chain Prediction Markets.
- [Invoices](https://github.com/lnbits/invoices) - Create invoices that you can send to your client to pay online over Lightning
- [Jukebox](https://github.com/lnbits/jukebox) - Easily create a jukebox using Spotify/LNbits
- [Free Lightning Address](https://github.com/lnbits/free-lnaddress-extension) - LNaddress on your domain. See [this](https://github.com/lnbits/lnbits/wiki/LNbits-Documentation#troubleshooting) on how to get the LNURL for a LNaddress
- [Rent Lightning Addresses on your domain](https://github.com/lnbits/lnaddress) - Rent LN Addresses on your domain
- [LNDhub](https://github.com/lnbits/lndhub) - Connect to your lnbits wallet from BlueWallet or Zeus
- [LNtickets](https://github.com/lnbits/lnticket) - Pay-per-word tickets
- [LNURLDevice](https://github.com/lnbits/lnurldevice) - For offline LNURL devices
- [LNURLp](https://github.com/lnbits/lnurlp) - Fixed Links to pay to static LN payment QR codes, etc)
- [Market Extension](https://github.com/lnbits/market) - Build your own shop stall on a virtual marketplace with LNbits
- [NOSTR-NIP5](https://github.com/lnbits/nostrnip5) - Allows users to sell NIP-05 verification to other nostr users on a domain they control.
- [NOSTR-RELAY](https://github.com/lnbits/nostr-relay-extension) - NOT READY YET - set up a free or paid Nostr Relay on LNbits
- [Offline Shop](https://github.com/lnbits/offlineshop) - Receive/verify lightning payments offline
- [Onchain wallet](https://github.com/lnbits/watchonly) - Monitor a BTC wallet and generate addresses for onchain payments
- [Paywall](https://github.com/lnbits/paywall) - Lightning paywalls
- [Satsdice](https://github.com/lnbits/satsdice) - Create static LNURL powered satsdices
- [SatsPay Server](https://github.com/lnbits/satspay) - Create onchain and LN charges. Includes webhooks. Needs the onchain wallet extension.
- [Scrub](https://github.com/lnbits/scrub) - Automatically forward funds that get paid to a wallet/LNURL
- [SMTP](https://github.com/lnbits/lnbits/tree/main/lnbits/extensions/smtp) - allows you to setup a smtp, to offer sending emails with it for a small fee
- [Split Payments](https://github.com/lnbits/splitpayments) - Split Payments extension allows for distributing payments across multiple wallets.
- [Streamer Copilot](https://github.com/lnbits/copilot) - Tip for video streamers, triggers animations. Another tutorial can be found [here](https://darthcoin.substack.com/p/lnbits-streamer-copilot)
)
- [Stream Alerts](https://github.com/lnbits/livestream) - Integrate Bitcoin Donations into your livestream alerts
- [Strike Extension](https://github.com/lnbits/strike) - Forward all received payments to your Strike account
- [Subdomains](https://github.com/lnbits/subdomains) - Sell subdomains
- [TipJar Extension](https://github.com/lnbits/tipjar) - Accept tips in Bitcoin, with small messages attached
- [TPoS](https://github.com/lnbits/tpos) - Mobile ready point-of-sale terminal
- [UserManager](https://github.com/lnbits/usermanager) - Make and manage users/wallets (useful if using LNbits in your software stack)
- [LNURLw Withdraw](https://github.com/lnbits/withdraw) - Mint LNURL-withdraws (Pull payments links, faucets, etc)

***

- [Pegging](https://github.com/lnbits/pegging) - Pegged Assets (Standard Sats Team maintains this extension)


***

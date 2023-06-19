
![photo_2023-02-23_23-51-23](https://user-images.githubusercontent.com/63317640/221048729-50f91506-0e04-4843-9e07-924092c0b206.jpg)

Installable Extensions and their decentralization came to life thanks to incredible [motorina0](https://github.com/motorina0).
Like WordPress, we will maintain a vetted collection of extensions, but each user is also free to install existing 3rd party ones - and to [create own LNbits extensions](https://github.com/lnbits/lnbits/wiki/LNbits-Documentation#developing-with-lnbits). The extension manifest is on a public repo anyone can submit to. 
Each extension is from now on pulled from its own repo when you install them explicitely (rather than all being packaged into LNbits core), for a slim and more secure LNbits 💪🚀 [All vetted extensions](https://github.com/lnbits/lnbits-extensions) are verified by a hash checksum 🍻 

Please note that any other extension you find on the wild west of the internet might not only not work but could also include malicious content as well. Dont trust - verify! Please report to the [LNbits Telegram Group](https://t.me/lnbits) if you experience smth suspicious.

To make use of all this we introduced a SuperUser, Admin-Users and plain Pleb accounts. We made a whole [chapter about the differences here](https://github.com/lnbits/lnbits/wiki/LNbits-Documentation#additional-guides). For those that like to activate them manually via CLI/Terminal this might be enough. All others please come back here once you understood those differences and you are ready to take off.

***


## Install Extensions

The LNbits Admin UI lets you change LNbits settings via the LNbits frontend. It is disabled by default and the first time you set the enviroment variable ```LNBITS_ADMIN_UI=true``` in the .env the settings are initialized and saved to the database and will be used (as long the UI is enabled). You will find the .env file within your lnbits/ or lnbits/apps/data folder by extending the command to list files in your directory with  ```ls -a``` (only ls is not enough to see systemfiles!) then open it with ```sudo nano lnbits.env```or whatever it is called in your implementation.  

On Umbrel it is called docker-compose.yml. 
But Umbrel has made it available in a special way, try this before messing with CLI if you are not firm with it. 
Copy your unique LNbits password from the LNbits' app store page https://apps.umbrel.com/app/lnbits 
Access the Super Admin page of LNbits at 'umbrel.local:3007/uuidv4/<your-lnbits-password>'. Replace '<your-lnbits-password>' with the password you copied before.
You can now install and uninstall extensions from this page.

On Citadel you can fetch it with ```sudo docker restart lnbits-main-1 && sleep 3 && sudo docker logs --tail=100 lnbits-main-1```.

On Start9 go to Properties, and open the Superuser URL from there.

On MyNode after you activated the Admin-UI (in your case its in /mnt/hdd/mynode/lnbits/) you should be able to see your superuser-id in the logs at this url http://mynode.local/status or find it in your lnbits directory mentioned above.  If start up messages have scrolled off, use http://mynode.local/apps and restart LNbits with ```sudo systemctl restart lnbits``` and you should be able to see what's happening in the log.

From there on the settings from the database instead those of the .env file are used. If you want to return to those settings you can just set ```LNBITS_ADMIN_UI=false``` and restart LNbits to take the .env again. 
On restart of LNbits you will find the link to the superuser-AdminUI in your terminal. Save if good and never share it.
See [this guide to become admin and define who is allowed to add which extensions](https://gist.github.com/callebtc/61417cce47ff00a8ed4d19c45f1ff10f). Demo video on [how to install and activate a new extension](https://www.youtube.com/watch?v=98VYC99s770) or [read here](https://github.com/lnbits/lnbits/blob/main/docs/guide/extension-install.md#install-new-extension).
Within the manifest you can also define correlations of those extensions in the new field "dependencies".
When the AdminUI is opened we can move on. 

**Please be aware that in some cases making use of the new features could mean that the QR of existing QR Codes will change (e.g. in LNURLdevices, LNURLp that especially is the case).**

Always make sure that you are on the right path when clicking on "Manage Server" ! 

This indicates you are logged in as superuser :

<img width="1030" alt="Bildschirmfoto 2023-05-14 um 20 54 23" src="https://github.com/lnbits/lnbits/assets/63317640/10a45170-8608-430a-a7dd-4bfa8d0bf9cc">


This indicates you are logged in as admin :

<img width="1019" alt="Bildschirmfoto 2023-05-14 um 20 54 01" src="https://github.com/lnbits/lnbits/assets/63317640/c3f5448e-1faf-48e9-889f-94db142808ae">

As an admin you only have available what the superuser installed and allowed you to enable and manage.

***

## Update Extensions

Now that the extensions are taken out of core LNbits we can also update each extension separately!

- Open your LNbits instance as super admin (not as a regular user. You will find the SuperUser-ID in your server logs on restart of LNbits. Use that to bookmark and manage LNbits from there in the future.)
Now lets install the new version of a given extension like extensively [described in the guide already linked above for installation](https://github.com/lnbits/lnbits/blob/main/docs/guide/extension-install.md#install-new-extension). In short:
- Go to "Mange extensions", click on "ALL", search for the one you want to update, e.g. LNURLp, click on "Manage"
- Open the details of the extension and click on the version you need, click "Install". You´re done!

If you reopen the extension now from the left panel you will see the changes, that came with the new version. 

**Note that this should only be done to update to a newer version and not to an old one.  This could mean loss of data!**


***

## Extensions new repo

You will find all vetted extensions in the superupser´s interface. However, since each extension has its own repo you might want to check out their code, readme or their release notes before installing them.
Each vetted extension gets a [video tutorial done from Ben](https://www.youtube.com/@lnbits9178/videos) when it is verified. By time being some may look different and might even have more features you will find described in detail in the repo of the extension. 
Also there is an [in-depth video presentation of the most famous LNbits extensions](https://youtu.be/ZTjFalYeOlA).

LNbits works based on the Lightning Network and is a big driver of the LNURL protocol. LNURL-requests are valid in two forms: either as https:// clearnet link (no self-signed certificates allowed) or as http:// v2/v3 onion link. To offer LNbits services like LNURLp/w QR codes or NFC Cards, that can be used in the wild, you will for some extensions need to open LNbits to clearnet (https) to unleash their potential.

- [Bleskomat](https://github.com/lnbits/bleskomat) - Connect one or more Bleskomat ATMs to LNbits wallet accounts
- [BoltCard](https://github.com/lnbits/boltcards) - Link a BoltCard (or another compatible NXP NTAG device) with an LNbits instance
- [BoltzSwap](https://github.com/lnbits/boltz-extension) - Make swaps LN <-> onchain with Boltz Exchange
- [Cashu](https://github.com/lnbits/cashu) - Create ecash mint for pegging in/out of ecash
- [Diagon Alley](https://github.com/lnbits/Diagon-Alley) - Decentralised Shop-in-Shop system
- [Deezy Swap](https://github.com/lnbits/deezy) - Make swaps LN <-> onchain with Deezy Swap
- [Discord Bot](https://github.com/lnbits/discordbot) - Provide LNbits wallets for all your Discord users
- [DJ Livestream](https://github.com/lnbits/livestream-extension) - DJs receive tips live and split with a producer
- [Events](https://github.com/lnbits/events) - Sell and register event tickets
- [Gerty](https://github.com/lnbits/gerty) - Use this extension for your Gerty gadgets. See Tooling-Section for the HW-requirements.
- [Hivemind](https://github.com/lnbits/hivemind) - Peer-to-Peer Oracle Protocol which absorbs accurate data into a blockchain so that Bitcoin-users can speculate in on-chain Prediction Markets.
- [Invoices](https://github.com/lnbits/invoices) - Create invoices that you can send to your client to pay online over Lightning
- [Jukebox](https://github.com/lnbits/jukebox) - Easily create a jukebox using Spotify/LNbits
- [Free Lightning Address](https://github.com/lnbits/free-lnaddress-extension) - LNaddress on your domain. See [this](https://github.com/lnbits/lnbits/wiki/LNbits-Documentation#troubleshooting) on how to get the LNURL for a LNaddress
- [Rent Lightning Addresses on your domain](https://github.com/lnbits/lnaddress) - Rent LN Addresses on your domain
- [LNDhub](https://github.com/lnbits/lndhub) - Connect to your lnbits wallet from BlueWallet or Zeus
- [LNtickets](https://github.com/lnbits/lnticket) - Pay-per-word tickets
- [LNURLDevice](https://github.com/lnbits/lnurldevice) - For offline LNURL devices
- [LNURLp](https://github.com/lnbits/lnurlp) - Fixed Links to pay to static LN payment QR codes, etc)
- [Marketplace](https://github.com/lnbits/market) - Build your own shop stall on a virtual marketplace with LNbits
- [NOSTR Market](https://github.com/lnbits/nostrmarket) - Build your own merchant shop stall on a virtual NOSTR marketplace with LNbits
- [NOSTR Client](https://github.com/lnbits/nostrclient) - an always-on extension that can open multiple connections to nostr relays and act as a multiplexer for other clients (required for NOSTR Market)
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
- [TipJar Extension](https://github.com/lnbits/tipjar) - Accept tips in Bitcoin (needs SatsPay Extension if you want to allow btc too)
- [TPoS](https://github.com/lnbits/tpos) - Mobile ready point-of-sale terminal
- [UserManager](https://github.com/lnbits/usermanager) - Make and manage users/wallets (useful if using LNbits in your software stack)
- [LNURLw Withdraw](https://github.com/lnbits/withdraw) - Mint LNURL-withdraws (Pull payments links, faucets, etc)

***

- [Pegging](https://github.com/lnbits/pegging) - Pegged Assets (Standard Sats Team maintains this extension)


***

[LNbits Documentation](https://github.com/lnbits/lnbits/wiki/LNbits-Documentation) | [LNbits Extensions](https://github.com/lnbits/lnbits/wiki/LNbits-Extensions) | [Building with LNbits](https://github.com/lnbits/lnbits/wiki/Tooling-&-Building-with-LNbits) | [Powered by LNbits](https://github.com/lnbits/lnbits/wiki/Powered-by-LNbits) | [Tutorials and Guides](https://github.com/lnbits/lnbits/wiki/Tutorials-and-Guides)
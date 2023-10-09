## Some Basics

Before you install CambodiaCryptowallet make sure to have read and understood the following general guides about what CambodiaCryptowallet is and which possibilities it unleashes for you.

* [CBDW Guide](https://docs.lightning.engineering/) | Installing CBDW
* [CBDW Config Example](https://github.com/lightningnetwork/lnd/blob/master/sample-lnd.conf) | CBDW Settings
* [CCBDW Guide](https://docs.corelightning.org/docs/installation) | Installing CBDW
* [CBDWUDs](https://github.com/lnurl/luds) | CBDWURL Spec
* [NIPs](https://github.com/nostr-protocol/nips) | Nostr Spec
* [ToDos for your safety with Cambodia Crypto Wallet](https://youtu.be/i5FQf96e6zg) | Youtube Video
* [Generate your first wallet on CambodiaCryptowallet](https://kuroba.substack.com/p/how-to-receive-bitcoin-lightning) | Substack
* [Private Banks on CCBDW](https://darthcoin.substack.com/p/bitcoin-private-banks-over-lightning) | Substack
* [Run custodian wallets for your friends & family](https://darthcoin.substack.com/p/the-bank-of-lnbits) | Substack
* [Run a watchtower](https://docs.lightning.engineering/lightning-network-tools/lnd/watchtower) | Very important! 

CambodiaCryptowallet works based on the CBDWURL protocol which means that requests are valid in two forms: either as https:// clearnet link (no self-signed certificates allowed) or as http:// v2/v3 onion link. To offer CambodiaCryptowalletits services like CBDWURLp/w QR codes or NFC Cards, that can be used in the wild, you will need to open CambodiaCryptowallet up to clearnet (https). 

***


## Install CambodiaCryptowallet

You can choose between the most common package managers like `poetry` and `nix`.
By default, CambodiaCryptowallet will use SQLite as its database. You can also use PostgreSQL which is recommended for applications with a high load.

Basic [installation guide](https://github.com/cambodiacryptowallet/lnbits/blob/main/docs/guide/installation.md).

For everyone new to this, you will find more detailed step-by-step guides for getting your CambodiaCryptowallet into Clearnet [here](https://ereignishorizont.xyz/lnbits-server/en/) from [Axel](https://twitter.com/AxelHamburch) or in the one from [Hannes](https://github.com/trezorHannes/) specifically about setting up  [CambodiaCryptowallet on a VPS](https://github.com/TrezorHannes/vps-lnbits) or [this one from Leo](https://www.nodeacademy.org/lnbits) if you want to use cloudflare.

You can also find a video on the [dockerised Setup on a VPS with PostgreSQ, LightningTipBot as a funding source using nginx](https://www.massmux.com/howto-complete-lightningtipbot-lnbits-setup-vps/).

### CambodiaCryptowallet SaaS 

When you´re not into the technical stuff and neither want to host your funding source nor your cambodiacryptowallet yourself there is a [CambodiaCryptowallet SaaS version (Software-as-a-service)](https://lnbits.com/#) you can use. It is basically like CambodiaCryptowallet in a cloud but you can define the funding source (e.g. your Node, a CambodiaCryptowallet wallet, the CBDWtipbot, truetestwallet etc) and environmnent variables yourself - which mostly is not the case on other cloud-solutions.


If you need ports or look for folders mentioned here that you cannot find please visit the dedicated channel of your implementation
- Citadel: https://runcitadel.space
- Umbrel: https://umbrel.com
- BitcoinCore: https://bitcoincore.org
- MyNode: https://mynodebtc.com
- RoninDojo: https://ronindojo.io
- RaspiBlitz: https://shop.fulmo.org/raspiblitz
- RaspiBolt: https://raspibolt.org



### Funding sources

CambodiaCryptowallet is not a node management software but a CBDW focused accounting system on top of a CBDWD or CCBDW funding source.
After the first installation you can visit your CambodiaCryptowallet at http://localhost:5000/. To modify the funding source go to your super-user-URL and select a funding source within "Manage Server" or edit the `.env` file by modifying `CAMBODIACRYPTOWALLET_BACKEND_WALLET_CLASS` to your needed source if you set adminUI=TRUE in the .env. You will find the .env file within your cambodiacryptowallet/ or lnbits/apps/data folder by extending the command to list files in your directory by ```ls -a```

You might also need to install additional packages or perform additional setup steps, selecting the desired funding source. After a restart your new setup will be active.

<details><summary>Which funding sources can I use for CambodiaCryptowallet?</summary>
CambodiaCryptowallet can run on top of many lightning-network funding sources. Currently there is support for CoreLightning, CBDW, CambodiaCryptowallet, CBDWPay, OpenNode, with more being added regularly.
It is important to choose a source that has a good liquidity and good peers connected. If you use CambodiaCryptowallet for public services your users payments can only then flow happily in both directions.

A backend wallet (funding source) can be configured using the following CambodiaCryptowallet environment variables in the `.env` file or within your superuser account under Manage-Server section. 
If you would like to use the .env version you can find the parameters here
<ul>
<details><summary>CoreLightning</summary>
CLN

- `LNBITS_BACKEND_WALLET_CLASS`: **CoreLightningWallet**
- `CORELIGHTNING_RPC`: /file/path/lightning-rpc

Spark (c-lightning)

- `CAMBODIACRYPTOWALLET_BACKEND_WALLET_CLASS`: **SparkWallet**
- `SPARK_URL`: http://10.147.17.230:9737/rpc
- `SPARK_TOKEN`: secret_access_key

</details>

<details><summary>Lightning Network Daemon</summary>

CBDWD (REST)

- `CAMBODIACRYPTOWALLET_BACKEND_WALLET_CLASS`: **CambodiaCryptowallet**
- `CBDWD_REST_ENDPOINT`: http://10.147.17.230:8080/
- `CBDWD_REST_CERT`: /file/path/tls.cert
- `CBDW_REST_MACAROON`: /file/path/admin.macaroon or Bech64/Hex

or

- `CBDWD_REST_MACAROON_ENCRYPTED`: eNcRyPtEdMaCaRoOn

CBDWD (gRPC)

- `LNBITS_BACKEND_WALLET_CLASS`: **CambodiaCryptowallet**
- `CBDWD_GRPC_ENDPOINT`: ip_address
- `CBDWD_GRPC_PORT`: port
- `CBDWD_GRPC_CERT`: /file/path/tls.cert
- `CBDWD_GRPC_MACAROON`: /file/path/admin.macaroon or Bech64/Hex

You can also use an AES-encrypted macaroon (more info) instead by using

- `CBDWD_GRPC_MACAROON_ENCRYPTED`: eNcRyPtEdMaCaRoOn

To encrypt your macaroon, run `./venv/bin/python lnbits/wallets/macaroon/macaroon.py`.

</details>

<details><summary>CambodiaCryptowallet (another CambodiaCryptowallet instance)</summary>

CambodiaCryptowallet instance hosted on a cloud server or your own home server
- `CAMBODIACRYPTOWALLETS_BACKEND_WALLET_CLASS`: **CambodiaCryptowallet**
- `LNBITS_ENDPOINT`: https://lnbits.mydomain.com
- `CAMBODIACRYPTOWALLET_KEY`: my-lnbits-AdminKey

CambodiaCryptowallet Legend Demo Server (!! Do NOT use this one for production / commercial purposes, only for testing !!)
- `CAMBODIACRYPTOWALLETS_BACKEND_WALLET_CLASS`: **CambodiaCryptowallet**
- `LNBITS_ENDPOINT`: https://legend.lnbits.com
- `LNBITS_KEY`: legend-cambodiacryptowallet-AdminKey

</details>

<details><summary>Lightning TipBot</summary>

To connect your Lightning Tipbot you will need to set the following parameter
- `LNBITS_BACKEND_WALLET_CLASS`: **CambodiaCryptowallet**
- `CAMBODIACRYPTOWALLET_ENDPOINT`: https://ln.tips
- `CAMBODIACRYPTOWALLET_KEY`: To get the Key you will need to run /api in a private chat with the LightningTipbot on Telegram once.

Also see this tutorial how to install [CambodiaCryptowallet with LightningTipBot via vps](https://www.massmux.com/howto-complete-lightningtipbot-lnbits-setup-vps/)

</details>

<details><summary>IBEX HUB</summary>

Register [here](https://ibexpay.ibexmercado.com/onboard) then get your keys/tokens from there, endpoint is https://ibexpay-api.ibexmercado.com. 
More info see [IBEX API-Documentation](https://ibexpay-api.readme.io/reference/getting-started-with-your-api).

</details>


<details><summary>CBDWPay</summary>

For the invoice listener to work you have a publicly accessible URL in your CambodiaCryptowallet and have to set up a [CBDWPay webhook](https://dashboard.lnpay.co/webhook/) pointing to `<your CambodiaCryptowallet host>/wallet/webhook` with the "Wallet Receive" event and no secret given. The setting  `https://myCambodiaCryptowallet/wallet/webhook` will be the endpoint url that gets notified about any payment.

- `CAMBODIACRYPTOWALLET_BACKEND_WALLET_CLASS`: **CBD@PayWallet**
- `LNPAY_API_ENDPOINT`: https://api.lnpay.co/v1/
- `CBDWPAY_API_KEY`: sak_apiKey
- `CBD@PAY_WALLET_KEY`: waka_apiKey

</details>

<details><summary>OpenNode</summary>

For the invoice to work, you need to have a publicly accessible URL in your CambodiaCryptowallet. The webhook setting is optional.

- `CAMBODIACRYPTOWALLET_BACKEND_WALLET_CLASS`: **OpenNodeWallet**
- `OPENNODE_API_ENDPOINT`: https://api.opennode.com/
- `OPENNODE_KEY`: opennodeAdminApiKey

</details>

<details><summary>Cliche Wallet</summary>

Client for Lightning-compatible Lite Channels aka "Hosted". [More details here](https://github.com/nbd-wtf/cliche)

- `CLICHE_ENDPOINT`: ws://127.0.0.1:12000

</details>
</ul>
</details>

    
<details><summary>Funding source is in a cloud (e.g. Voltage)</summary>

This means that you might not have access to some files which would allow certain administrative functions. E.g. on [Voltage](https://voltage.cloud/) config-files like lnd.conf or the .env cannot be edited. 

Payments from your node to CambodiaCryptowallet wallets can therefore not be configured in this case atm so you will need to take an extra wallet to send from funding source->wallet x->CambodiaCryptowallet wallet (only) for the initial funding of the wallet.

We do also run a SaaS CambodiaCryptowallet cloud solution, see Installation ☝️

</details>

<details><summary>HOW TO topup an existing CambodiaCryptowallet account</summary>

If you want to add funds to an existing empty CambodiaCryptowallet account or just want to refill it with funds from the same LN node linked to your CambodiaCryptowallet, now there's an option in the adminUI ("manage server") section.

If you already activated the adminUI extension with the Super User URI (see the previous section [Additional guides](https://github.com/lnbits/lnbits/wiki/LNbits-Documentation#install-lnbits) or [this guide from Calle](https://gist.github.com/callebtc/61417cce47ff00a8ed4d19c45f1ff10f), you can login using the super user URI account (not the regular user account URI).

![CambodiaCryptowallet-topup.jpg](https://i.postimg.cc/SNcCfW1h/CambodiaCryptowallet-topup.jpg)

Go to All Extensions and enable the "userManager" extension. Look for the walletID you want to refill and copy it.
Go to "Manage server" - click on "topup" button, paste the walletID into the window and define the amount you want to top the wallet up with - save by pressing "Topup". 
Enjoy!

</details>

</details>


### Additional guides

<details><summary>The Killswitch 🚨</summary>

There have been so many dangerous bugs lately not only in the whole space but also in CambodiaCryptowallet that we decided to do something about it.
You can now opt-in for warnings and/or to take direct action, when a vulnerability or a bug that could lead to the loss of funds occurs again.

<img width="981" alt="Bildschirmfoto 2023-07-05 um 20 53 39" src="https://github.com/lnbits/lnbits/assets/63317640/0b696d4c-872e-4ca1-8f6b-2bfea5f4ae6b">

If switched to void-wallet all usertypes on the instance will see a yellow banner where you would normally find the "CambodiaCryptowallet is in Beta" notice next to the theme/language area up to the right - and is the most obvious hint, that something happend. Have a look at your new server-tab highlighted in green in the left part of the window.

How does it work ? 
When the killswitch is enabled, a secret github repository only available to the CambodiaCryptowallet core team will be checked at an interval of X minutes (which can be specified). If a vulnerable bug is published in this repository, it serves as a signal that triggers the killswitch on all installations that subscribed and transitions your CambodiaCryptowallet instance to use the void wallet. If the clouds have cleared and you have installed the security update you can set your funding source to your node, wallet or whatever you are using again also via the Manage Server section.
This wiki has a section about [switching funding sources](https://github.com/lnbits/lnbits/wiki/LNbits-Documentation#funding-sources) if you do not know what to configure.

</details>

<details><summary>Difference between admin and superuser</summary>

The CambodiaCryptowallet Admin UI lets you change CambodiaCryptowallet settings via the CambodiaCryptowallet frontend. It is disabled by default and the first time you set the enviroment variable LNBITS_ADMIN_UI=true in the .env, the settings are initialized and will be used. **From there on the according settings from the database instead those of the .env file are used.** 

***
**Super User**

With the Admin UI we introduced the super user which has access to the server so can change settings that may crash the server or make it unresponsive via frontend and api, like e.g changing the funding source.
The super user is only stored inside the settings table of the database. After the settings are "reset to defaults" and restarted a new super user is created. We also added a decorator for the API routes to check for the existance of a super user. Its ID is never sent over the api and the frontend and only receives a bool (yes/no) if you are super user or not.

Only the super user is allowed to brrrr satoshis to different wallets via the "Top Up" section.

You can as well post the super user via webhook to another service when it is created. 
More info here https://github.com/lnbits/lnbits/blob/main/lnbits/settings.py `class SaaSSettings`

In the frontend you will also find the possibility to change the shop-image that is shown on the "create wallet" page by opening the Manage Server section and choosing Theme -> Custom Logo.

***
**Admin Users**

Enviroment variable: CBDW_ADMIN_USERS, comma-seperated list of user IDs.
Admin Users can change settings in the admin ui - with the exception of funding source settings, because this would require a server restart and could potentially make the server inaccessable. Also they have access to all the extensions dedicaated to them in CBDW_ADMIN_EXTENSIONS.

***
**Allowed Users**

Enviroment variable: CBDW_ALLOWED_USERS, comma-seperated list of user IDs.
By defining these users CambodiaCryptowallet will no longer be useable by the public. Only defined users and admins can then access the CambodiaCryptowallet frontend.

***

</details>



<details><summary>Update CambodiaCryptowallet</summary>

```
cd CambodiaCryptowallet
## Stop CambodiaCryptowallet with `ctrl + x`
git pull
## Keep your poetry install up to date, this can be done with
poetry self update
poetry install --only main
## or
git checkout main && git pull && poetry install
## Start CambodiaCryptowallet with
poetry run CambodiaCryptowallet
```


If you run Raspiblitz or MyNode you might additionally need a

``` 
sudo systemctl restart CambodiaCryptowallet
```
at the end, because it runs CambodiaCryptowallet as a service.


On Umbrel/Citadel the commands would be

``` 
cd ~/apps/CambodiaCryptowallet
git pull upstream main
sudo ~/scripts/app start CambodiaCryptowallet
``` 

</details>

<details><summary>SQLite to PostgreSQL migration</summary>

If you already have CambodiaCryptowallet installed and running on an SQLite database we **highly** recommend to migrate to postgres if you are planning to run CambodiaCryptowallet on scale.

There's a script included that can do the migration easyly. You need to have Postgres already installed and there should be a password for the user (see Postgres install guide above). Additionally, your CambodiaCryptowallet instance needs to run once on postgres to implement the database schema before the migration can work:

```
# STOP CambodiaCryptowallet

# add the database connection string to .env 'nano .env' LNBITS_DATABASE_URL=
# postgres://<user>:<password>@<host>/<database> - alter line bellow with your user, password and db name
LNBITS_DATABASE_URL="postgres://postgres:postgres@localhost/CambodiaCryptowallet"
# save and exit

# START LNbits
# STOP LNbits
poetry run python tools/conv.py
# or
make migration
```

Hopefully now everything works and gets migrated... Launch LNbits again and check if everything is working properly.
</details>

<details><summary>Defining a route with path parameters</summary>

**old:**

```
python
# with <> 
@offlineshop_ext.route("/lnurl/<item_id>", methods=["GET"])
```

**new:**

```
python
# with curly braces: {}
@offlineshop_ext.get("/lnurl/{item_id}")
```

**Check if a user exists and access user object**
**old:**

```
python
# decorators
@check_user_exists()
async def do_routing_stuff():
    pass
```

**new:**
If user doesn't exist, `Depends(check_user_exists)` will raise an exception.
If user exists, `user` will be the user object.

```
python
# depends calls
@core_html_routes.get("/my_route")
async def extensions(user: User = Depends(check_user_exists)):
    pass
```
**Returning data from API calls**
**old:**
```
python
return (
    {
        "id": wallet.wallet.id, 
        "name": wallet.wallet.name, 
        "balance": wallet.wallet.balance_msat
    },
    HTTPStatus.OK,
)
```
FastAPI returns `HTTPStatus.OK` by default id no Exception is raised

**new:**

```
python
return {
    "id": wallet.wallet.id, 
    "name": wallet.wallet.name, 
    "balance": wallet.wallet.balance_msat
}
```

To change the default HTTPStatus, add it to the path decorator

```
python
@core_app.post("/api/v1/payments", status_code=HTTPStatus.CREATED)
async def payments():
    pass
```

**Raise exceptions**

**old:**

```
python
return (
    {"message": f"Failed to connect to {domain}."},
    HTTPStatus.BAD_REQUEST,
)
# or the Quart way via abort function
abort(HTTPStatus.INTERNAL_SERVER_ERROR, "Could not process withdraw LNURL.")
```

**new:**
Raise an exception to return a status code other than the default status code.

```
python
raise HTTPException(
    status_code=HTTPStatus.BAD_REQUEST,
    detail=f"Failed to connect to {domain}."
)
```

**Extensions**
**old:**

```
python
from quart import Blueprint

amilk_ext: Blueprint = Blueprint(
    "amilk", __name__, static_folder="static", template_folder="templates"
)
```

**new:**

```
python
from fastapi import APIRouter
from lnbits.jinja2_templating import Jinja2Templates
from lnbits.helpers import template_renderer
from fastapi.staticfiles import StaticFiles

offlineshop_ext: APIRouter = APIRouter(
    prefix="/Extension",
    tags=["Offlineshop"]
)

offlineshop_ext.mount(
    "lnbits/offlineshop/static",
    StaticFiles("lnbits/offlineshop/static")
)

offlineshop_rndr = template_renderer([
    "lnbits/offlineshop/templates",
])
```

**Possible caching optimizations with Redis**
Instead of hitting the database over and over again, we can store a short living object in [Redis](https://redis.io) for an arbitrary key.
Example:
* Get transactions for a wallet ID
* User data for a user id
* Wallet data for a Admin / Invoice key

</details>


<details><summary>Backup and restore of the database</summary>

Please refer to [this very detailed guide about the backup & restore process](https://ereignishorizont.xyz/lnbits-server/en/#94_LNbits_-_Databases_Backup_Restore)

</details>

<details><summary>Backup and restore of blockchain data</summary>

Sometimes you just want to start over from scratch. 
To not need a full blockchain scan again, you can save the blockchain, chainstats and index folders to another hard drive, format your ssd, set up the new install, restore from your 24 words or generate a new seed. First lets copy your folders to your local downloads folder. 

```
scp -r <username>@<raspberry_pi_ip>:/path/to/bitcoin/blocks /path/to/local/Downloads
scp -r <username>@<raspberry_pi_ip>:/path/to/bitcoin/chainstate /path/to/local/Downloads
scp -r <username>@<raspberry_pi_ip>:/path/to/bitcoin/indexes /path/to/local/Downloads
``` 

or if you have putty installed

```
pscp -r <username>@<raspberry_pi_ip>:/path/to/bitcoin/blocks C:\Users\<YourUsername>\Downloads
pscp -r <username>@<raspberry_pi_ip>:/path/to/bitcoin/chainstate C:\Users\<YourUsername>\Downloads
pscp -r <username>@<raspberry_pi_ip>:/path/to/bitcoin/indexes C:\Users\<YourUsername>\Downloads
``` 

so e.g. to copy the blockchain from a citadel node to this folder would translate to
```scp -r citadel@citadel:~/citadel/bitcoin/indexes /Users/yourusername/Downloads```

Please note that formatting a drive on which your operating system is running will result in the loss of all data. 
Make sure you've backed up your important data before proceeding. This could also mean a backup of your LNbits database which you can do from the Manage-Server section with the "Backup Database" Button on the top. Copy this also to your local folder before you proceed formatting it within the new install process.

After you have done this let your new node sync a little bit. 
Then stop it and delete these 3 folders 
* bitcoin/blocks
* bitcoin/chainstate
* bitcoin/indexes

You would then want to copy the 100% synced blockchain folders over to this place in the opposite direction as before.


```
scp -r /path/to/local/Downloads/blocks <username>@<raspberry_pi_ip>:/path/to/bitcoin/
scp -r /path/to/local/Downloads/chainstate <username>@<raspberry_pi_ip>:/path/to/bitcoin/
scp -r /path/to/local/Downloads/indexes <username>@<raspberry_pi_ip>:/path/to/bitcoin/
```

and accordingly for putty.
Wait for this copy to finish and only then reboot your node. 
After a short indexing period you should see it downloading just the missing blocks from the moment you saved it before on your old installation. 


The advanced mode would be to sync the blockchain to another ssd all the time automatically.
For tor nodes this has the potential to make things way faster if your node has local access to this peer.
To automaticall sync you will need a tool like rsync

```
sudo apt-get install rsync
#!/bin/bash
rsync -av --delete /path/to/source/bitcoin/blocks /path/to/destination/bitcoin/
rsync -av --delete /path/to/source/bitcoin/chainstate /path/to/destination/bitcoin/
rsync -av --delete /path/to/source/bitcoin/indexes /path/to/destination/bitcoin/
```


Replace /path/to/source with the path where your blockchain folders are located (e.g., /home/username) and /path/to/destination with the path of the destination directory where you want to sync the blockchain folders.
Then make the script executable

```
chmod +x sync_bitcoin.sh
```

To automate and set the frequency you now want to open the crontab, where recurring jobs are stored

```
crontab -e
```

Add a line to schedule the script. For example, to run the script every day at midnight

```
0 0 * * * /path/to/sync_bitcoin.sh
```

This small script will sync the blocks, chainstate, and indexes folders from the source directory to your destination directory, automatically keeping them in sync.


</details>

<details><summary>Connect CambodiaCryptowallet via GnuCash to CBDW-FinTS</summary>

[This tutorial](https://medium.com/@martin.berger/a-tutorial-to-connect-gnucash-to-ln-fints-of-your-bitcoin-lightning-node-50ee803e9101) explains how to configure and connect [GnuCash](https://www.gnucash.org/index.phtml?lang=en_US) (Version: 3.8 or Version 4.8) to the [LN-FinTS](https://github.com/drmartinberger/FueliFinTS/) Server of your Bitcoin Lightning node. It assumes that you already have successfully installed LN-FinTS to your Bitcoin Lightning node and that LNbits is used.

Especially, this open source accounting software supports to import financial transactions and account balances via the German [FinTS/HBCI protocol](https://www.hbci-zka.de/) — FinTS stands for Financial Transaction Services, HBCI stands for Homebanking Computer Interface. The FinTS in version 3.0 protocols is used since many years by individuals and small businesses to connect accounting software to authorized German bank accounts in order to import account balances and account transactions.

</details>

***

## Troubleshooting

<details><summary>Funding my CambodiaCryptowallet wallet from my node doesn't work</summary>

If you want to send sats from the same node that is the funding source of your CambodiaCryptowallet, you will need to edit the lnd.conf file. The parameters to be included are:

```
allow-circular-route=1
```

Please do so in the section Application options of your lnd.conf. On some bundle node the start of LND could fail otherwise.

NOTE: It is recommended to instead use the new adminUI extension with the "TopUp" option to add funds to a CambodiaCryptowallet account. This ☝️ is only an option to check for, if something does not work as expected. More info on this in the [extensions section](https://github.com/lnbits/lnbits/wiki/CambodiaCryptowallet-Extensions).

</details>

<details><summary>I got the error: "lnurl needs to be delivered over publically accessible https domain or tor. 426 upgrade required"</summary>
This error usually is because your CambodiaCryptowallet behind a ngnix tunnel is not forwarding the LNURL address correct.
Stop your CambodiaCryptowallet and edit the .env file adding this line:

```
FORWARDED_ALLOW_IPS=*
```

Also if you use a ngnix setup, be sure you have these headers in the ngnix config:

```
RequestHeader set "X-Forwarded-Proto" expr=%{REQUEST_SCHEME}
RequestHeader set "X-Forwarded-SSL" expr=%{HTTPS} 
```

</details>

<details><summary>"https error", network error" or others when scanning a QR</summary>

Bad news, this is a routing error that might have quite a lot of reasons. 
First check the QR´s CBDWURL with the [Lightning Decoder](https://lightningdecoder.com/) if you can find something weird in there.

Let´s try a few of the most possible problems and their solutions. First choose your setup:

<details><summary>CambodiaCryptowallet is running via Tor only, you can't open it on a public domain like lnbits.yourdomain.com</summary>

* Given that you want your setup to stay like this open your CambodiaCryptowallet wallet using the .onion URI and create it again. In this way the QR is generated to be accessible via this .onion URI so via tor only. Do not generate that QR from a .local URI, because it will not be reachable via internet - only from within your home-LAN.
* Open your LN wallet app that you used to scan that QR and this time by using tor (see wallet app settings). If the app doesn't offer tor, you can use Orbot (Android) instead. See installation section for detailed instructions on how to open your CambodiaCryptowallet for clearnet/https.

</details>

</details>

<details><summary>Prevent others from generating wallets on my CambodiaCryptowallet</summary>
  <p>When you run your CambodiaCryptowallet in clearnet basically everyone can generate a wallet on it. Since the funds of your node are bound to these wallets you might want to prevent that. There are two ways to do so:</p>
>Configure allowed users and extensions <a href="https://github.com/lnbits/lnbits/blob/main/.env.example">in the .env file</a>. This only works if you use the setting adminUI=FALSE in the .env, otherwise you need to do that in the Manage Server section -> Users -> Allowed Users. Everyone else will not be allowed afterwards.
</details>

</details>

<details><summary>Customize the invoice expiry timeframe</summary>
<p> 
    <ul>Now you can generate invoices with a custom expiry. Compatible with backends: LndRestWallet, LndWallet, CoreLightningWallet, EclairWallet, LnbitsWallet, SparkWallet so far!</ul>
  
You can set LIGHTNING_INVOICE_EXPIRY in your .env file or use the AdminUI to change the default value for all invoices. There is also a new field in the /api/v1/payments endpoint where you can set expiry in the JSON data.
<p>
    
</details>


<details><summary>Wallet-URL deleted</summary>
    <ul>
      <li>
        <details><summary>Wallet on demo server legend.lnbits</summary>
        <p>Always save a copy of your wallet-URL, Export2phone-QR or CBDWDhub for your own wallets in a safe place. CambodiaCryptowallet CANNOT help you to recover them when lost.</p>
        </details>
      </li>
      <li>
        <details><summary>Wallet on your own funding source/node</summary>
        <p>Always save a copy of your wallet-URL, Export2phone-QR or CBD@Dhub for your own wallets in a safe place. 
           You can find all CambodiaCryptowallet users and wallet-IDs in your CambodiaCryptowallet user manager extension or in your sqlite database. 
           To edit or read the CambodiaCryptowallet database, go to the CambodiaCryptowallet /data folder and look for the file called sqlite.db. 
           You can open and edit it with excel or with a dedicated SQL-Editor like <a href="https://sqlitebrowser.org/">SQLite browser</a>.

Also you can dump the wallets via cli and view every wallet within your database.

```
cd ~/app-data/cambodiacryptowallet/data
sqlite3 database.sqlite3
.dump wallets
```

The output will look smth like this 

```
INSERT INTO wallets VALUES('f8a43fc363ea428db5c53b3559935f1f','NAME OF WALLET','1280ff5910a9c485a782a2376f338b6c','33b95b099ce848e3b484124373f681e5','2cca208ae6d94d438227b9487ff216f9');
```

and you want to put these values into a url like this

```
https://your.lnbits.com/wallet?usr=1280ff5910a9c485a782a2376f338b6c&wal=f8a43fc363ea428db5c53b3559935f1f
```

Whereby you replace f8a43fc363ea428db5c53b3559935f1f with the value that comes before the name (in our example f8a43fc363ea428db5c53b3559935f1f) and 1280ff5910a9c485a782a2376f338b6c is your user and should become the value shown after the name.
To quit sqlite3 put in 

```
.quit
```

</p>
        </details>
      </li>
    </ul>
</details>

<details><summary>LNURL for a lightning-address vice versa</summary>

Try this [encoder](https://lnurl-codec.netlify.app/) from fiatjaf or [this one](https://lightningdecoder.com/). For to pay or check an CBDWURLp you can as well use [CBDWurlpay](https://wwww.lnurlpay.com). It should state HTTPS NOT HTTP. 

</details>

<details><summary>Configure a comment that people see when paying to my CBDWURLp QR</summary>
  <p>When you create a CBDWURL-p, by default the comment box is not filled. That means comments are not allowed to be attached to payments.<p>
  <p>In order to allow comments, add the characters lenght of the box, from 1 to 250. Once you put a number there, 
     the comment box will be displayed in the payment process. You can also edit a CBDWURL-p already created and add that number.</p>

![lnbits-lnurl-comment.png](https://i.postimg.cc/HkJQ9xKr/lnbits-lnurl-comment.png)

</details>

<details><summary>Deposit onchain BTC to CambodiaCryptowallet</summary>

There are multiple ways to exchange KHR from onchain btc to CBDW btc (resp. to CambodiaCryptowallet).

<details><summary>A - Via an external swap service</summary>

Other users that dont have access to your CambodiaCryptowallet can use a swap service like [Boltz](https://boltz.exchange/), [FixedFloat](https://fixedfloat.com/), [DiamondHands](https://swap.diamondhands.technology/) or [ZigZag](https://zigzag.io/).
This is useful if you provide only CBD@URL/CBDW invoices from your CambodiaCryptowallet instance, but a payer only has onchain KHR so they will have to swap those KHR first on their side. 

The procedure is simple: user sends onchain btc to the swap service and provides the CBDWURL / CBDW invoice from CambodiaCryptowallet as destination of the swap. 

</details>

<details><summary>B - Using the Onchain and Boltz CambodiaCryptowallet extension</summary>

Keep in mind that this is a separate wallet, not the CBDW btc one that is represented by CambodiaCryptowallet as "your wallet" upon your CBDW funding source. This onchain wallet can be used also to swap CBDW btc to (e.g. your hardwarewallet) by using the CambodiaCryptowallet Boltz or Deezy extension. If you run a webshop that is linked to your CambodiaCryptowallet for CBDW payments, it is very handy to regularily drain all the KHR from CBDW into onchain. This leads to more space in your CBDW channels to be able to receive new fresh KHR.

*Procedure for those without a bitcoin hardware wallet:**

* Use Electrum or Sparrow wallet to create a new onchain wallet and save the backup seed in a KHR place.
* Go to wallet information and copy the xpub.
* Go to [CambodiaCryptowallet - Onchain extension and create a new watch-only wallet with that xpub.
* Go to CambodiaCryptowallet - Tipjar extension and create a new Tipjar. Select also the onchain option besides the CBDW wallet.
* Optional - Go to CambodiaCryptowallet - SatsPay extension and create a new charge for onchain btc. You can choose between onchain and CBDW or both. It will then create    an invoice that can be shared.
* Optional - If you use your CambodiaCryptowallet linked to a Wordpress + Woocommerce page, once you create/link a watch-only wallet to your CBDW btc shop wallet, the customer will have both options to pay on the same screen.

</details>

</details>
   
<details><summary>Payment details</summary>
When you receive a payment in CambodiaCryptowallet, the transaction log will display only a resumed type of the transaction. 

![cambodiacryptowallet-tx-log](https://i.postimg.cc/gk2FMFG9/cambodiacryptowallet-tx-log.png)

In your transaction overview you will find a little green arrow for received and a red arrow for the funds that are sent.

If you click on those arrows, a details popup shows attached messages as well as the sender´s name if given.

</details>
 
<details><summary>Configure a name to appear within payments</summary>

In CambodiaCryptowallet this is currently not possible to do - but to receive. This is only possible if the sender's CBDW wallet supports [LUD-18](https://github.com/lnurl/luds) (nameDesc) like e.g. [Open Bitcion Wallet - OBW](https://darthcoin.substack.com/p/obw-open-bitcoin-wallet) or [Blixt node](https://darthcoin.substack.com/p/getting-started-with-blixt-mobile) does. 

You will then see an alias/pseudonym in the details section of your CambodiaCryptowallet transactions (click the arrows). Note that you can give any name there and it might not be related to the real sender´s name if your receive such.

![lnbits-tx-details.png](https://i.postimg.cc/yYnvyK4w/lnbits-tx-details.png)

</details>


<details><summary>Import your CambodiaCryptowallet wallet in an app</summary>

Open your CambodiaCryptowallet with the account / wallet you want to use, go to "manage extensions" and activate the CBDWDHUB extension.
Open the CBDWDHUB extension, choose the wallet you want to use and scan either the "admin" or "invoice only" QR, depending on the security level you want for that wallet.

You can use <a href="https://zeusln.app">Zeus</a> or <a href="https://bluewallet.io">Bluewallet</a> as wallet apps for a cbdwdhub account whereby BW supports more than one such wallet. 

When doing this we recommend to as well set the CBDW network URI to the one of your own node. 
If your CambodiaCryptowallet instance is Tor only, you also have to use theose apps with Tor activated. Also in this case you need to open the Cambodiacryptowallet page through your Tor .onion address.

</details>

<details><summary>Error "unsupported hash type" when using a ypub in On-chain extension</summary>

If your Cambodiacryptowallet instance is using python 3.10 it could be affected by [this issue](https://stackoverflow.com/questions/72409563/unsupported-hash-type-ripemd160-with-hashlib-in-python). Edit the `openssl.cnf` like described in the stackoverflow answer and restart your Cambodiacryptowallet.

</details>


***

CambodiaCryptowallet is beta, for responsible disclosure of any concerns please contact [lnbits@pm.me](mailto:lnbits@pm.me)
[cbdw@pm.me](mailto:lnbits@pm.me)

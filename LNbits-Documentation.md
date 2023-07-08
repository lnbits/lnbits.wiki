## Some Basics

Before you install LNbits make sure to have read and understood the following general guides about what LNbits is and which possibilities it unleashes for you.

* [LND Guide](https://docs.lightning.engineering/) | Installing LND
* [LND Config Example](https://github.com/lightningnetwork/lnd/blob/master/sample-lnd.conf) | Optional LND Settings
* [CLN Guide](https://lightning.readthedocs.io/index.html) | Installing CLN
* [LUDs](https://github.com/lnurl/luds) | LNURL Specifications
* [NIPs](https://github.com/nostr-protocol/nips) | Nostr Specifications
* [ToDos for your safety with LNbits](https://youtu.be/i5FQf96e6zg) | Youtube Video
* [Generate your first wallet on LNbits](https://kuroba.substack.com/p/how-to-receive-bitcoin-lightning) | Substack post
* [Private Banks on the Lightning Network](https://darthcoin.substack.com/p/bitcoin-private-banks-over-lightning) | Substack post
* [Run custodian wallets for your friends & family](https://darthcoin.substack.com/p/the-bank-of-lnbits) | Substack post

LNbits works based on the LNURL protocol which means that requests are valid in two forms: either as https:// clearnet link (no self-signed certificates allowed) or as http:// v2/v3 onion link. To offer LNbits services like LNURLp/w QR codes or NFC Cards, that can be used in the wild, you will need to open LNbits up to clearnet (https). Start with the installation procedure and go on to the additional guides for help on how to https LNbits afterwards.

***


## Install LNbits

<details><summary>Installation procedures</summary>

You can choose between the most common package managers like `poetry` and `nix`.
By default, LNbits will use SQLite as its database. You can also use PostgreSQL which is recommended for applications with a high load (see guide below).
If you have problems installing LNbits using these instructions, please have a look at the [Troubleshooting](#troubleshooting) section.

<details><summary>Option 0: LNbits SaaS (recommended)</summary>

When you´re not into the technical stuff and neither want to host your funding source nor your lnbits yourself there is a [LNbits as Software-as-a-service](https://lnbits.com/#) you can use. It is basically like LNbits in a cloud but you can define the funding source (e.g. your Node, a LNbits wallet, the LNtipbot, fakewallet etc) and environmnent variables yourself - which mostly is not the case on other cloud-solutions.


</details>

<details><summary>Option 1: poetry (recommended)</summary>

Mininum poetry version to have is ^1.2, but it is recommended to use latest poetry. (including OSX)


apt update

apt upgrade

apt install gnupg git curl software-properties-common python3-cffi python3-cffi-backend libffi-dev python3-distutils python3-distutils-extra libtool libpq-dev


Create a user for the package and install rust and poetry for only that user.

adduser --system --home /var/lib/lnbits --disabled-password lnbits
su -s /bin/bash - lnbits
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"
export PATH=${PATH}:${HOME}/.local/bin
echo 'export PATH=${PATH}:${HOME}/.local/bin' >> ~/.profile
curl -sSL https://install.python-poetry.org | python3 -
git clone https://github.com/lnbits/lnbits.git
cd lnbits/
poetry env use python3.9
poetry install --only main

You may ned to 'pip3 install' a few python packages from the lnbits user.

</details>

<details><summary>Option 2: Nix</summary>

> Note: currently not supported while we make some architectural changes on the path to leave beta

```
git clone https://github.com/lnbits/lnbits.git
cd lnbits
# Modern debian distros usually include Nix, however you can install it with:
# 'sh <(curl -L https://nixos.org/nix/install) --daemon', or use setup here https://nixos.org/download.html#nix-verify-installation

nix build .#lnbits
mkdir data

```

**Running the server**

```
# .env variables are currently passed when running
LNBITS_DATA_FOLDER=data LNBITS_BACKEND_WALLET_CLASS=LNbitsWallet LNBITS_ENDPOINT=https://legend.lnbits.com LNBITS_KEY=7b1a78d6c78f48b09a202f2dcb2d22eb ./result/bin/lnbits --port 9000
```

</details>



<details><summary>Option 3: Fly.io</summary>

Fly.io is a docker container hosting platform that has a generous free tier. You can host LNbits for free on Fly.io for personal use.

First, sign up for an account at [Fly.io](https://fly.io) (no credit card required) and install the Fly.io CLI onto your device [here](https://fly.io/docs/getting-started/installing-flyctl/). 

After the installation is completed, the command will output a command you need to copy/paste/run to get `fly` into your `$PATH`. 

```
flyctl was installed successfully to /home/ubuntu/.fly/bin/flyctl
Manually add the directory to your $HOME/.bash_profile (or similar)
  export FLYCTL_INSTALL="/home/ubuntu/.fly"
  export PATH="$FLYCTL_INSTALL/bin:$PATH"
```

You can either run those commands followed by `source ~/.bash_profile` or you'll have to call Fly from `~/.fly/bin/flyctl`.
Once installed, run the following commands.

```
git clone https://github.com/lnbits/lnbits.git
cd lnbits
fly auth login
[complete login process]
fly launch
```

You'll be prompted to enter an app name, region, postgres (choose no), deploy now (choose no).
You'll now find a file in the directory called `fly.toml`. Open that file and modify/add the settings. 

Note: Be sure to replace `${PUT_YOUR_LNBITS_ENV_VARS_HERE}` with all relevant environment variables in `.env` or `.env.example`. Environment variable strings should be quoted here, so if in `.env` then you should have `LNBITS_ENDPOINT=https://legend.lnbits.com` in `fly.toml` `LNBITS_ENDPOINT="https://legend.lnbits.com"`.

Note: Don't enter secret environment variables here. Fly.io offers secrets (via the `fly secrets` command) that are exposed as environment variables in your runtime. So, for example, if using the LND_REST funding source, you can run `fly secrets set LND_REST_MACAROON=<hex_macaroon_data>`.

```
...
kill_timeout = 30
...

...
[mounts]
  source="lnbits_data"
  destination="/data"
...

...
[env]
  HOST="127.0.0.1"
  PORT=5000
  LNBITS_FORCE_HTTPS=true
  FORWARDED_ALLOW_IPS="*"
  LNBITS_DATA_FOLDER="/data"
  
  ${PUT_YOUR_LNBITS_ENV_VARS_HERE}
...

...
[[services]]
  internal_port = 5000
...

```

Next, create a volume to store the sqlite database of LNbits. Be sure to choose the same region for the volume that you chose earlier.

```
fly volumes create lnbits_data --size 1
```

You're ready to deploy! Run `fly deploy` and follow the steps to finish deployment. Select a `region` (optional, choose the same as you did for the storage volume previously created), `postgres` (choose no), `deploy` (choose yes).

You can use `fly logs` to view the application logs, or `fly ssh console` to get a ssh shell for the running container.

</details>

<details><summary>Option 4: Docker installation</summary>

To install using docker you first need to build the docker image as:

```
git clone https://github.com/lnbits/lnbits.git
cd lnbits
docker build -t lnbits .
```

You can launch the docker in a different directory, but make sure to copy `.env.example` from lnbits there

```
cp <lnbits_repo>/.env.example .env
```

and change the configuration in `.env` as required and create the data directory

```
mkdir data
```

Now the image can be run:

```
docker run --detach --publish 5000:5000 --name lnbits -e "LNBITS_BACKEND_WALLET_CLASS='FakeWallet'" --volume ${PWD}/.env:/app/.env --volume ${PWD}/data/:/app/data lnbits
```

Finally you can access your lnbits on your machine at port 5000.
</details>


<details><summary>Optional: Install with PostgreSQL database</summary>

If you want to use LNbits at scale, we recommend using PostgreSQL as the backend database. Install Postgres and setup a database for LNbits:

```
# on debian/ubuntu 'sudo apt-get -y install postgresql'
# or follow instructions at https://www.postgresql.org/download/linux/

# Postgres doesn't have a default password, so we'll create one.
sudo -i -u postgres
psql
# on psql
ALTER USER postgres PASSWORD 'myPassword'; # choose whatever password you want
\q
# on postgres user
createdb lnbits
exit

```

Now we need to edit the `.env` file.

```
# add the database connection string to .env 'nano .env' LNBITS_DATABASE_URL=
# postgres://<user>:<myPassword>@<host>:<port>/<lnbits> - alter line bellow with your user, password and db name
LNBITS_DATABASE_URL="postgres://postgres:postgres@localhost:5432/lnbits"
# save and exit
```

If you run on a M1/2 you might run into problems (Python-dotenv could not parse statement) that can be overcome with 

```
export DOCKER_DEFAULT_PLATFORM=linux/amd64
```

see [this issue](https://github.com/psycopg/psycopg2/issues/1360).

[SQL DB viewer ressources](https://wiki.postgresql.org/wiki/Community_Guide_to_PostgreSQL_GUI_Tools) or [this one for iOS]( https://postgresapp.com/downloads.html).


**SQLite to PostgreSQL migration**

If your installed with SQLite and want to change that there is a migration script tools/conv.py that helps users migrate from SQLite to PostgreSQL. This script also copies all extension databases to the new backend.

</details>

<details><summary>How to install LNbits on Raspibolt machine</summary>

If you have a Raspibolt node and want to add LNbits on it, here is a [step by step guide how to install and configure LNBits](https://raspibolt.org/guide/bonus/lightning/lnbits.html) on clearnet and make LNbits accessible via https.

</details>


For everyone new to this, you will find a step-by-step guide for most options including getting your LNbits into Clearnet [here](https://ereignishorizont.xyz/lnbits-server/en/) that [Axel](https://twitter.com/AxelHamburch) made or the one from [Hannes](https://github.com/trezorHannes/) on [how to set up LNbits on a VPS](https://github.com/TrezorHannes/vps-lnbits).
If you are more experienced go on with Additional Guides -> Clearnet after installation.


If you need ports or look for folders mentioned here that you cannot find please visit the dedicated channel of your implementation
- Citadel: https://runcitadel.space
- Umbrel: https://umbrel.com
- BitcoinCore: https://bitcoincore.org
- MyNode: https://mynodebtc.com
- RoninDojo: https://ronindojo.io
- RaspiBlitz: https://shop.fulmo.org/raspiblitz
- RaspiBolt: https://raspibolt.org

</details>

<details><summary>Problems installing? Let´s try some common dependencies</summary>

```

curl -sSL https://install.python-poetry.org | python3 -
# Once the above poetry install is completed, use the installation path printed to the terminal and replace the path in the following commandPATH="/home/user/.local/bin:$PATH"

sudo apt install python3.9 python3.9-distutils

sudo apt install python3.9-dev gcc build-essential

sudo apt install pkg-config libffi-dev libpq-dev libssl-dev

sudo apt-get install gnupg

sudo apt-get install curl

sudo apt-get install git

sudo apt install software-properties-common

sudo add-apt-repository ppa:deadsnakes/ppa

sudo apt update

# If you used venv
./venv/bin/pip install setuptools wheel

```

Also you can search for your problem in the Troubleshooting section at the end of [this guide](https://ereignishorizont.xyz/lnbits-server/en/) that [Axel](https://twitter.com/AxelHamburch) made. 

</details>


### Funding sources

<details><summary>Have a look at the options</summary>

LNbits is not a node management software but a ⚡️LN only accounting system on top of a funding source.
After the first installation you can visit your LNbits at http://localhost:5000/. To modify the funding source go to your super-user-URL shown in the logs and select a funding source within "Manage Server" (DarthCoin has made a [guide on this here](https://darthcoin.substack.com/p/lnbits-saas-a-solution-for-schools?utm_source=profile&utm_medium=reader2)
) or edit the `.env` file by modifying `LNBITS_BACKEND_WALLET_CLASS` to your needed source. You will find the .env file within your lnbits/ or lnbits/apps/data folder by extending the command to list files in your directory by```ls -a```

You might also need to install additional packages or perform additional setup steps, selecting the desired funding source. After a restart your new setup will be active.

<details><summary>Which funding sources can I use for LNbits?</summary>
LNbits can run on top of many lightning-network funding sources. Currently there is support for CoreLightning, LND, LNbits, LNPay, OpenNode, with more being added regularly.
It is important to choose a source that has a good liquidity and good peers connected. If you use LNbits for public services your users payments can only then flow happily in both directions.

A backend wallet (funding source) can be configured using the following LNbits environment variables in the `.env` file or within your superuser account under Manage-Server section. 
If you would like to use the .env version you can find the parameters here
<ul>
<details><summary>CoreLightning</summary>
CLN

- `LNBITS_BACKEND_WALLET_CLASS`: **CoreLightningWallet**
- `CORELIGHTNING_RPC`: /file/path/lightning-rpc

Spark (c-lightning)

- `LNBITS_BACKEND_WALLET_CLASS`: **SparkWallet**
- `SPARK_URL`: http://10.147.17.230:9737/rpc
- `SPARK_TOKEN`: secret_access_key

</details>

<details><summary>Lightning Network Daemon</summary>

LND (REST)

- `LNBITS_BACKEND_WALLET_CLASS`: **LndRestWallet**
- `LND_REST_ENDPOINT`: http://10.147.17.230:8080/
- `LND_REST_CERT`: /file/path/tls.cert
- `LND_REST_MACAROON`: /file/path/admin.macaroon or Bech64/Hex

or

- `LND_REST_MACAROON_ENCRYPTED`: eNcRyPtEdMaCaRoOn

LND (gRPC)

- `LNBITS_BACKEND_WALLET_CLASS`: **LndWallet**
- `LND_GRPC_ENDPOINT`: ip_address
- `LND_GRPC_PORT`: port
- `LND_GRPC_CERT`: /file/path/tls.cert
- `LND_GRPC_MACAROON`: /file/path/admin.macaroon or Bech64/Hex

You can also use an AES-encrypted macaroon (more info) instead by using

- `LND_GRPC_MACAROON_ENCRYPTED`: eNcRyPtEdMaCaRoOn

To encrypt your macaroon, run `./venv/bin/python lnbits/wallets/macaroon/macaroon.py`.

</details>

<details><summary>LNbits (another LNbits instance)</summary>

LNbits instance hosted on a cloud server or your own home server
- `LNBITS_BACKEND_WALLET_CLASS`: **LNbitsWallet**
- `LNBITS_ENDPOINT`: https://lnbits.mydomain.com
- `LNBITS_KEY`: my-lnbits-AdminKey

LNbits Legend Demo Server (!! Do NOT use this one for production / commercial purposes, only for testing !!)
- `LNBITS_BACKEND_WALLET_CLASS`: **LNbitsWallet**
- `LNBITS_ENDPOINT`: https://legend.lnbits.com
- `LNBITS_KEY`: legend-lnbits-AdminKey

</details>

<details><summary>Lightning TipBot</summary>

To connect your Lightning Tipbot you will need to set the following parameter
- `LNBITS_BACKEND_WALLET_CLASS`: **LnTipsWallet**
- `LNBITS_ENDPOINT`: https://ln.tips
- `LNBITS_KEY`: To get the Key you will need to run /api in a private chat with the LightningTipbot on Telegram once.

Also see this tutorial how to install [LNbits with LightningTipBot via vps](https://www.massmux.com/howto-complete-lightningtipbot-lnbits-setup-vps/)

</details>

<details><summary>IBEX HUB</summary>

Register [here](https://ibexpay.ibexmercado.com/onboard) then get your keys/tokens from there, endpoint is https://ibexpay-api.ibexmercado.com. 
More info see [IBEX API-Documentation](https://ibexpay-api.readme.io/reference/getting-started-with-your-api).

</details>


<details><summary>LNPay</summary>

For the invoice listener to work you have a publicly accessible URL in your LNbits and have to set up a [LNPay webhook](https://dashboard.lnpay.co/webhook/) pointing to `<your LNbits host>/wallet/webhook` with the "Wallet Receive" event and no secret given. The setting  `https://mylnbits/wallet/webhook` will be the endpoint url that gets notified about any payment.

- `LNBITS_BACKEND_WALLET_CLASS`: **LNPayWallet**
- `LNPAY_API_ENDPOINT`: https://api.lnpay.co/v1/
- `LNPAY_API_KEY`: sak_apiKey
- `LNPAY_WALLET_KEY`: waka_apiKey

</details>

<details><summary>OpenNode</summary>

For the invoice to work, you need to have a publicly accessible URL in your LNbits. The webhook setting is optional.

- `LNBITS_BACKEND_WALLET_CLASS`: **OpenNodeWallet**
- `OPENNODE_API_ENDPOINT`: https://api.opennode.com/
- `OPENNODE_KEY`: opennodeAdminApiKey

</details>

<details><summary>Cliche Wallet</summary>

Client for Lightning-compatible Lite Channels aka "Hosted". [More details here](https://github.com/nbd-wtf/cliche)

- `CLICHE_ENDPOINT`: ws://127.0.0.1:12000

</details>
</ul>
</details>

<details><summary>Funding source only available via tor (e.g. Umbrel)</summary>

<ul>
<details><summary>Connecting over Tor</summary>

If you want to keep your LN node behind Tor but still want to have a LNbits instance on clearnet (https / domain), you can also install it on a separate machine with Linux OS, in the same LAN as your node or on a VPS remotely, following the normal [install instructions](https://github.com/lnbits/lnbits/wiki/LNbits-Documentation#install-options).

Add Tor service on that Linux machine so you could connect to your Tor only LN node.

Once you installed LNbits you can use the funding source from your Tor only LN node using the .onion address. See the previous section how to configure in the .env file the funding sources.

In this way you can manage the separate LNbits instance and change the funding source anytime against any other LN node.
</details>

<details><summary>Connecting over Tailscale</summary>

For a more stable and faster connection with your Tor node, you can use also [Tailscale](https://tailscale.com/). This is a private VPN encrypted connection towards your node. Umbrel and other platforms already have included this app, easy to install.

Once is installed, you will get a private IP like 10.10.1.x for your LN node. Same for your LNbits server.

Now go to your LNbits .env file and edit it with your specific funding source, using that Tailscale IP as host.

</details>
</ul>
</details>
    
<details><summary>Funding source is in a cloud</summary>

This means that you might not have access to some files which would allow certain administrative functions. E.g. on [Voltage](https://voltage.cloud/) config-files like lnd.conf or the .env cannot be edited. 

Payments from your node to LNbits wallets can therefore not be configured in this case atm so you will need to take an extra wallet to send from funding source->wallet x->LNbits wallet (only) for the initial funding of the wallet.

We do also run a SaaS LNbits cloud solution, see Installation options ☝️

</details>

<details><summary>HOW TO topup an existing LNbits account</summary>

If you want to add funds to an existing empty LNbits account or just want to refill it with funds from the same LN node linked to your Lnbits, now there's an option in the adminUI ("manage server") section.

If you already activated the adminUI extension with the Super User URI (see the previous section [Additional guides](https://github.com/lnbits/lnbits/wiki/LNbits-Documentation/#additional-guides) or [this guide from Calle](https://gist.github.com/callebtc/61417cce47ff00a8ed4d19c45f1ff10f), you can login using the super user URI account (not the regular user account URI).

![lnbits-topup.jpg](https://i.postimg.cc/SNcCfW1h/lnbits-topup.jpg)

Go to All Extensions and enable the "userManager" extension. Look for the walletID you want to refill and copy it.
Go to "Manage server" - click on "topup" button, paste the walletID into the window and define the amount you want to top the wallet up with - save by pressing "Topup". 
Enjoy!

</details>

</details>


### Additional guides

<details><summary>The Killswitch 🚨</summary>

There have been so many dangerous bugs lately in the whole space but also in LNbits that we decided to do something about it.
You can now opt-in for warnings and/or to take direct action. when a vulnerability or a bug that could lead to the loss of funds occurs again.

<img width="981" alt="Bildschirmfoto 2023-07-05 um 20 53 39" src="https://github.com/lnbits/lnbits/assets/63317640/0b696d4c-872e-4ca1-8f6b-2bfea5f4ae6b">

If switched to void-wallet all usertypes on the instance will see a yellow banner where you would normally find the "LNbits is in Beta" notice next to the theme/language area up to the right - and is the most obvious hint, that something happend. Have a look at your new server-tab highlighted in green in the left part of the window.

How does it work ? 
When the killswitch is enabled, a secret github repository only available to the LNbits core team will be checked at an interval of X minutes (which can be specified). If a vulnerable bug is published in this repository, it serves as a signal that triggers the killswitch on all installations that subscribed and transitions your lnbits instance to use the void wallet. If the clouds have cleared and you have installed the security update you can set your funding source to your node, wallet or whatever you are using again also via the Manage Server section.
This wiki has a section about [switching funding sources](https://github.com/lnbits/lnbits/wiki/LNbits-Documentation#funding-sources) if you do not know what to configure.

</details>

<details><summary>Activate AdminUI (aka Manage Server)</summary>

The LNbits Admin UI lets you change LNbits settings via the LNbits frontend. It is disabled by default and the first time you set the enviroment variable LNBITS_ADMIN_UI=true in the .env the settings are initialized and saved to the database and will be used (as long the UI is enabled). **From there on the according settings from the database instead those of the .env file are used.** 

On restart of LNbits you will find the link to the superuser-AdminUI in your terminal resp. in your logs. Save if good and never share it. When the AdminUI is opened we can move on.

First lfets unterstand what each user can / not do.

For bundle-nodes please find a description on [how to activate the admin-ui here](https://github.com/lnbits/lnbits/wiki/LNbits-Extensions)

***
**Super User**

With the Admin UI we introduced the super user, which is initially created by the Admin UI and a success message in the server logs. The super user has access to the server so can change settings that may crash the server or make it unresponsive via frontend and api, like e.g changing the funding source.
The super user is only stored inside the settings table of the database. After the settings are "reset to defaults" and restarted
a new super user is created.
We also added a decorator for the API routes to check for the existance of a super user.

Its ID is never sent over the api and the frontend and only receives a bool (yes/no) if you are super user or not.

Only the super user is allowed to brrrr satoshis to different wallets, see ff.

You can as well post the super user via webhook to another service when it is created. 
More info here https://github.com/lnbits/lnbits/blob/main/lnbits/settings.py `class SaaSSettings`

In the frontend you will also find the possibility to change the shop-image that is shown on the "create wallet" page by choosing the "ads enabled" feature.

***
**Admin Users**

Enviroment variable: LNBITS_ADMIN_USERS, comma-seperated list of user IDs.
Admin Users can change settings in the admin ui - with the exception of funding source settings, because this would require a server restart and could potentially make the server inaccessable. Also they have access to all the extensions dedicaated to them in LNBITS_ADMIN_EXTENSIONS.

***
**Allowed Users**

Enviroment variable: LNBITS_ALLOWED_USERS, comma-seperated list of user IDs.
By defining these users LNbits will no longer be useable by the public. Only defined users and admins can then access the LNbits frontend.

***
**How to activate manually**

Hints:
- You will find the .env file in the lnbits/data folder of your installation by extending the command to list files in your directory to ```ls -a```
- On MyNode, Umbrel and Citadel the .env is named different and located here /apps/lnbits/docker-compose.yml
-  On MyNode you will find your logs in http://mynode.local/status.  If start up messages have scrolled off, then http://mynode.local/apps and Restart LNbits and you should be able to see the line stating the SuperUser URL. 


```
$ sudo systemctl stop lnbits.service
$ cd ~/lnbits
$ sudo nano .env
```
-> set: `LNBITS_ADMIN_UI=true`

Start LNbits in the terminal window
``` 
$ poetry run lnbits 
```
It will now show you the super user account in your log entries (!):

`SUCCESS | ✔️ Access super user account at: https://127.0.0.1:5000/___wallet?usr=5711d7___..`
The `/wallet?usr=..` is your super user account. You just have to append it to your normal LNbits web domain.

After that you will find the __`Admin` / `Manage Server`__ between `Wallets` and `Extensions`

This is where you can define the interface access. Use e.g. TOPUP to fund dedicated wallets, restrict access rights to your extensions only for admins or generally deactivate them for everyone, define users and their access to certain extensions. Basically everything you did in the classic settings of the .env file.
Be careful: If you set `RESET TO DEFAULTS` a new super user account is created. The old one is then no longer valid!

To get these new settings running we need a last command

```
sudo systemctl start lnbits.service
```

</details>

<details><summary>Install missing extensions after update</summary>
Now that the extensions are taken out of core and you have made yourself Admin by following the ToDos from "Activate Admin-UI" ☝️ you will need to get access to the extensions you have used before including the data you saved (yes, its still in the database).
Totes sorry for that, but this is the only way we can keep the core of LNbits not only clean but safe for you.
Please be aware to only install, what you are using, to keep all possible attack vectors small.

For the process after this [Calle](https://gist.github.com/callebtc) made another [tutorial on how to become the boss over your extensions in your instance again](https://github.com/lnbits/lnbits/blob/main/docs/guide/extension-install.md#install-new-extension). 
If you experience trouble and your window differs from the documented one try CTRL+F5 to update your browser-cache (yes, seriously!).

If you want to install a bunch/all extensions you need to add this (not recommended!!) to your env

````
LNBITS_EXTENSIONS_DEFAULT_INSTALL="watchonly,satspay,streamalert,tipjar,lnticket,invoices,boltcards,paywall,subdomains,discordbot,bleskomat,jukebox,splitpayments,withdraw,example,tpos,smtp,livestream,ngrok,events,lndhub,lnurlpayout,diagonalley,copilot,lnurlpos,deezy,lnaddress,satsdice,offlineshop,lnurlp,usermanager,cashu,nostrnip5,gerty,scrub,hivemind,boltz,market,lnurldevice"
````

Further info on this in the section [Extensions](https://github.com/lnbits/lnbits/wiki/LNbits-Extensions)
</details>

<details><summary>Clearnet https / Reverse Proxy</summary>

LNbits works based on the LNURL protocol which requests are valid in two forms: either as https:// clearnet link (no self-signed certificates allowed) or as http:// v2/v3 onion link. To offer LNbits services like LNURLp/w QR codes or NFC Cards, that can be used in the wild, you will need to open LNbits to clearnet.

<details><summary>Reverse proxy for https or nip-05 using Caddy (recommended!)</summary>

Caddy is an open-source, HTTP/2-enabled web server that is designed to be simple, fast, and secure. It supports automatic HTTPS encryption, HTTP/2, and other modern web technologies out of the box, with minimal configuration required. Caddy is known for its user-friendly configuration syntax, which is designed to be easy to read and write. It also features a plugin system that allows users to extend its functionality with a wide variety of third-party plugins.

Use Caddy to make your LNbits installation accessible on clearnet via a dedicated sub/domain and https certficate.
Point your domain to the IP of the server you're running LNbits on by creating an `A` record.

Install Caddy on the server
https://caddyserver.com/docs/install#debian-ubuntu-raspbian

```
sudo caddy stop
```
Create a Caddyfile
```
sudo nano Caddyfile
```
Assuming your LNbits is running on port `5000` add:

```
lnbits.yourdomain.com {
  handle /api/v1/payments/sse* {
    reverse_proxy 0.0.0.0:5000 {
      header_up X-Forwarded-Host lnbits.yourdomain.com
      transport http {
         keepalive off
         compression off
      }
    }
  }
  reverse_proxy 0.0.0.0:5000 {
    header_up X-Forwarded-Host lnbits.yourdomain.com
    header_up X-Forwarded-Proto https
  }
}
```
Save and exit `CTRL + x`

```
sudo caddy start
```

For the Nip05-extension change the Caddyfile to this

```
my.lnbits.instance {
    reverse_proxy {your_lnbits} 
}

nip.5.domain {
    route /.well-known/nostr.json {
        rewrite * /nostrnip5/api/v1/domain/{domain_id}/nostr.json
        reverse_proxy {your_lnbits} 
    }
}
```

If you feel you want to be guided in doing this AND understand more about your LNbits and SSH in general please refer to the [step-by-step guide on LNbits over Caddy from Axel here](https://ereignishorizont.xyz/lnbits-server/en/)

</details>

<details><summary>Reverse proxy with automatic https using nginx</summary>

**One tip: Dont use this. Its is unnessecarily complicated to set up. Rather use the caddy version ☝️😅**

We will refer to our domain as yourdomain.com, and for our LNbits subdomain we’ll refer to as lnbits.yourdomain.com.
SSH onto your device and use your package manager to install the necessary packages.

```
sudo add-apt-repository ppa:certbot/certbot <-- This adds the certbot repository
sudo apt update
sudo apt install nginx certbot
```

DNS configuration

Now we need to set up an A record pointing lnbits.yourdomain.com to your public machine IP at your Domain-Provider´s Interface.
If you’re not behind a VPN, ifconfig.me will show you your IP.

If you run on dynDNS instead of having an own fixed IP it’s also recommended that you set up a DNS updater, so that your A record automatically updates to your latest IP in case your ISP changes it. Some providers have dedicated applications for this. Others utilise a single unique string URL that when hit, is updated with hitter’s IP. If you use a provider that employs this method (or delegated your domain to one who does), feel free to use the following python script:
https://gitlab.com/Fragments-form-function/multi-scripts/-/blob/master/DNS-Script.py
Download/copy it, place it on your server and follow its further instructions.


Port-Forwarding in your router

On your home router forward port 443 and point it to the IP of the device you install nginx + certbot on like e.g. the IP of your Raspberry PI. 

Settings could look like this

````
Name: LNbits NGINX HTTPS
IP address: IP RASPBERRY
Source port/WAN: 443
Destination port/LAN: 443
Protocol: TCP
````

(Just) If your ISP does not allow you to port-forward a standard port such as 443, you may choose another port and change the nginx configuration accordingly and include this in your config

```
location / {
        proxy_pass $forward_scheme://$server:$port; 
 proxy_set_header Host $http_host;
 proxy_set_header X-Forwarded-Proto $scheme;
}
````

Both if you are using 443 or any other port we now move along with the

SSL Certificate

We assume here, that a challenge txt is fine for you. If you´d like to use another method for your certificate check https://certbot.eff.org/instructions?ws=nginx&os=debianbuster.

On the device you installed certbot on, run:

```
sudo certbot certonly --manual --preferred-challenges dns
```

Certbot will ask you for the domain and to place a TXT record for _acme-challenge.lnbits.yourdomain.com with a string it gives as the value. Give it the lowest TTL you can(5 mins is fine), as you’ll remove this TXT record once validated.
Once the TXT record is in place open another SSH terminal window and run

```
dig -t txt _acme-challenge.lnbits.yourdomain.com
```

every few minutes until the string appears. This can take 15-30 minutes. Your challenge won’t timeout.
Once the record is successfully retrieved from dig hit Enter on certbot to receive your certificate. If it didn’t work, retry, give it more time. It can take a while for DNS to propagate.

Your new certificate should be at /etc/letsencrypt/live/lnbits.yourdomain.com/. Remember this path as we’ll need it shortly.


Configuring nginx reverse-proxy

Navigate to /etc/nginx/sites-available/ so that we can define a config file there.
We start doing so with the nano text editor  

```
nano reverse-proxy.conf
```

Once inside, you’ll want set up a new server block dedicated to LNbits. This is where the magic happens.

```
server {
    listen 443 ssl; # Here, you'll tell nginx to listen on port 443 for SSL connections
	server_name lnbits.yourdomain.com; 
    access_log /var/log/nginx/reverse-access.log; # Go to for troubleshooting
    error_log /var/log/nginx/reverse-error.log; # Go to for troubleshooting
    location / {
	proxy_pass http://10.13.37.5:5000 # Change this to point to your LNbits private IP:port (localhost if bundle node or at-home installation or from your VPS or even cloud supplier where LNbits runs on)
	proxy_set_header Upgrade $http_upgrade;
	proxy_set_header X-Forwarded-Proto https;
	proxy_set_header Host $host;
        proxy_http_version 1.1; # Ensures that replies are re-written to lnbits.yourdomain.com (as opposed to the private IP or .onion) 
}
    ssl on; # This is important and declares connections should be secured with SSL.
    ssl_certificate /etc/letsencrypt/live/lnbits.yourdomain.com/fullchain.pem; # Point to the fullchain.pem 
    ssl_certificate_key /etc/letsencrypt/live/lnbits.yourdomain.com/privkey.pem; # Point to the private key
```


Now we test and restart our services 

```
sudo nginx -t
sudo systemctl reload reverse-proxy.conf
````

You´re done :) 

</details>

<details><summary>Running behind an apache2 reverse proxy over https</summary>

Install apache2 and enable apache2 mods

```
apt-get install apache2 certbot
a2enmod headers ssl proxy proxy-http
```
create a ssl certificate with letsencrypt

```
certbot certonly --webroot --agree-tos --text --non-interactive --webroot-path /var/www/html -d lnbits.org
```
create a apache2 vhost at: /etc/apache2/sites-enabled/lnbits.conf

```
cat <<EOF > /etc/apache2/sites-enabled/lnbits.conf
<VirtualHost *:443>
  ServerName lnbits.org
  SSLEngine On
  SSLProxyEngine On
  SSLCertificateFile /etc/letsencrypt/live/lnbits.org/fullchain.pem
  SSLCertificateKeyFile /etc/letsencrypt/live/lnbits.org/privkey.pem
  Include /etc/letsencrypt/options-ssl-apache.conf
  LogLevel info
  ErrorLog /var/log/apache2/lnbits.log
  CustomLog /var/log/apache2/lnbits-access.log combined
  RequestHeader set "X-Forwarded-Proto" expr=%{REQUEST_SCHEME}
  RequestHeader set "X-Forwarded-SSL" expr=%{HTTPS}
  ProxyPreserveHost On
  ProxyPass / http://localhost:5000/
  ProxyPassReverse / http://localhost:5000/
  <Proxy *>
      Order deny,allow
      Allow from all
  </Proxy>
</VirtualHost>
EOF
```
restart apache2

```
service restart apache2
```

</details>

<details><summary>Using https without reverse proxy</summary>

The most common way of using LNbits via https is to use a reverse proxy such as Caddy, nginx, or ngriok. However, you can also run LNbits via https without additional software. This is useful for development purposes or if you want to use LNbits in your local network.

We have to create a self-signed certificate using `mkcert`. Note that this certiciate is not "trusted" by most browsers but that's fine (since you know that you have created it) and encryption is always better than clear text.

**Install mkcert**
You can find the installation instructions for `mkcert` [here](https://github.com/FiloSottile/mkcert).

Install mkcert on Ubuntu:

```
sudo apt install libnss3-tools
curl -JLO "https://dl.filippo.io/mkcert/latest?for=linux/amd64"
chmod +x mkcert-v*-linux-amd64
sudo cp mkcert-v*-linux-amd64 /usr/local/bin/mkcert
```

**Create certificate**
To create a certificate, first `cd` into your LNbits folder and execute the following command on Linux:

```
openssl req -new -newkey rsa:4096 -x509 -sha256 -days 3650 -nodes -out cert.pem -keyout key.pem
```
This will create two new files (`key.pem` and `cert.pem `).

Alternatively, you can use mkcert ([more info](https://kifarunix.com/how-to-create-self-signed-ssl-certificate-with-mkcert-on-ubuntu-18-04/)):

```
# add your local IP (192.x.x.x) as well if you want to use it in your local network
mkcert localhost 127.0.0.1 ::1
```

You would want to then pass the certificate files to uvicorn when starting LNbits:

```
./venv/bin/uvicorn lnbits.__main__:app --host 0.0.0.0 --port 5000 --ssl-keyfile ./key.pem --ssl-certfile ./cert.pem
```

</details>

<details><summary>Run bundle node (over Tor) + LNbits via clearnet domain</summary>

If you want your setup to stay behind Tor then only apps, POS and wallets that have tor activated can communicate with your wallets.

Most likely you will have trouble when people try to redeem your voucher through onion or when importing your LNbits wallets into a wallet-app that doesn't support Tor. If you plan to let LNbits wallets interact with clearnet (domain/IP) shops and services you should consider [setting up hybrid mode for your node](https://github.com/TrezorHannes/Dual-LND-Hybrid-VPS).

Also If you want to run LNbits on your Umbrel but want it to be reached through clearnet, [Uxellodunum made an extensive guide](https://community.getumbrel.com/t/how-to-configure-umbrel-lnbits-app-without-tor/604) on how to do it.

</details>

<details><summary>Tor LN node + LNBits over Tailscale/Wireguard</summary>

Let's consider you have a bundle Tor node (Umbrel, myNode, Citadel etc) and you want to run a LNBits instance on another machine but not in the same LAN.

The option is to use [Tailscale](https://tailscale.com) as a private VPN tunnel. Usually Tailscale come already available in almost all these bundle nodes (Umbrel, myNode, Citadel etc) so with just one click you can install it and get a private IP. All the communication is secured and encrypted, Tailscale is based on Wireguard protocol and is free.

Install Tailscale on your LNbits machine (with the same Tailscale account) and get a private IP for this machine too.

Now, configure your new LNbits instance to point to the Tailscale IP of your Tor node (see the instructions to edit the .env config file and please add LNBITS_ADMIN_UI=true if its not given there). And done! Tailscale will use its tunnel to communicate between both machines.

For a documentation on Wireguard please have a look at Hannes Tutorial about how to [setup VPS-LNbits with WireGuard VPN](https://github.com/TrezorHannes/vps-lnbits-wg).


</details>

</details>


<details><summary>LNbits as a systemd service</summary>

Systemd is great for taking care of your LNbits instance. It will start it on boot and restart it in case it crashes. If you want to run LNbits as a systemd service on your Debian/Ubuntu/Raspbian server create a file at `/etc/systemd/system/lnbits.service` with the following content:

```
# Systemd unit for lnbits
# /etc/systemd/system/lnbits.service

[Unit]
Description=LNbits
# you can uncomment these lines if you know what you're doing
# it will make sure that lnbits starts after lnd (replace with your own backend service)
#Wants=lnd.service
#After=lnd.service

[Service]
# replace with the absolute path of your LNbits installation
WorkingDirectory=/home/lnbits/lnbits
# same here. run `which poetry` if you can't find the poetry binary
ExecStart=/home/lnbits/.local/bin/poetry run lnbits
# replace with the user that you're running LNbits on
User=lnbits
# Making a file masking of denying on reading files to all other users
UMask=0027
Restart=always
TimeoutSec=120
RestartSec=30
Environment=PYTHONUNBUFFERED=1

[Install]
WantedBy=multi-user.target
```

Save the file and run the following commands:

```
sudo systemctl enable lnbits.service
sudo systemctl start lnbits.service
```

</details>

<details><summary>Update LNbits</summary>

```
cd lnbits
## Stop LNbits with `ctrl + x`
git pull
## Keep your poetry install up to date, this can be done with
poetry self update
poetry install --only main
## or
git checkout main && git pull && poetry install
## Start LNbits with
poetry run lnbits
```


If you run Raspiblitz or MyNode you might additionally need a

``` 
sudo systemctl restart lnbits
```
at the end, because it runs LNbits as a service.


On Umbrel/Citadel the commands would be

``` 
cd ~/apps/lnbits
git pull upstream main
sudo ~/scripts/app start lnbits
``` 



<details><summary>Updating LNBITSto the github version</summary>

UMBREL / CITADEL

```
sudo cp -r ~/umbrel/app-data/lnbits ~/umbrel/app-data/lnbits-backup
cd ~/umbrel/app-data/lnbits
sudo git pull https://github.com/lnbits/
sudo cp ~/umbrel/app-data/lnbits/config.py ~/config.py.bak
sudo nano ~/umbrel/docker-compose.yml
## in the volume-area add
- ./app-data/lnbits:/lnbits-data
- ./app-data/lnbits/config.py:/lnbits/config.py
sudo docker-compose build lnbits
sudo docker-compose up -d lnbits
sudo docker-compose logs -f lnbits
```

NOTE that updating from github is reckless. It should only be  done for versions that your bundle node provider has accessible through their app-store. It you update to a newer version than that things can happen..


</details>

<details><summary>SQLite to PostgreSQL migration</summary>

If you already have LNbits installed and running on an SQLite database we **highly** recommend to migrate to postgres if you are planning to run LNbits on scale.

There's a script included that can do the migration easyly. You need to have Postgres already installed and there should be a password for the user (see Postgres install guide above). Additionally, your LNbits instance needs to run once on postgres to implement the database schema before the migration can work:

```
# STOP LNbits

# add the database connection string to .env 'nano .env' LNBITS_DATABASE_URL=
# postgres://<user>:<password>@<host>/<database> - alter line bellow with your user, password and db name
LNBITS_DATABASE_URL="postgres://postgres:postgres@localhost/lnbits"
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

<details><summary>Backup and Restore of the database</summary>

Please refer to [this very detailed guide about the backup & restore process](https://ereignishorizont.xyz/lnbits-server/en/#94_LNbits_-_Databases_Backup_Restore)

</details>

</details>

***

## Troubleshooting

<details><summary>Some common errors and solutions</summary>

![photo_2023-04-08_14-36-13](https://user-images.githubusercontent.com/63317640/230721646-aad3a458-3cb0-4033-bccc-cfd8e32d0f78.png)



<details><summary>Funding my LNbits wallet from my node doesn't work</summary>

If you want to send sats from the same node that is the funding source of your LNbits, you will need to edit the lnd.conf file. The parameters to be included are:

```
allow-circular-route=1
```

Please do so in the section Application options of your lnd.conf. On some bundle node the start of LND could fail otherwise.

NOTE: It is recommended to instead use the new adminUI extension with the "TopUp" option to add funds to a LNbits account. This ☝️ is only an option to check for, if something does not work as expected. More info on this in the [extensions section](https://github.com/lnbits/lnbits/wiki/LNbits-Extensions).

</details>

<details><summary>I got the error: "lnurl needs to be delivered over publically accessible https domain or tor. 426 upgrade required"</summary>
This error usually is because your LNbits behind a ngnix tunnel is not forwarding the LNURL address correct.
Stop your LNbits and edit the .env file adding this line:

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
First check the QR´s LNURL with the [Lightning Decoder](https://lightningdecoder.com/) if you can find something weird in there.

Let´s try a few of the most possible problems and their solutions. First choose your setup:

<details><summary>LNbits is running via Tor only, you can't open it on a public domain like lnbits.yourdomain.com</summary>

* Given that you want your setup to stay like this open your LNbits wallet using the .onion URI and create it again. In this way the QR is generated to be accessible via this .onion URI so via tor only. Do not generate that QR from a .local URI, because it will not be reachable via internet - only from within your home-LAN.
* Open your LN wallet app that you used to scan that QR and this time by using tor (see wallet app settings). If the app doesn't offer tor, you can use Orbot (Android) instead. See section Additional Guides -> https your LNbits section for detailed instructions.

</details>

<details><summary>Prevent others from generating wallets on my lnbits</summary>
  <p>When you run your LNbits in clearnet basically everyone can generate a wallet on it. Since the funds of your node are bound to these wallets you might want to prevent that. There are two ways to do so:</p>
>Configure allowed users and extensions <a href="https://github.com/lnbits/lnbits/blob/main/.env.example">in the .env file</a>. You can find <a href="https://github.com/lnbits/lnbits/wiki/LNbits-Extensions">more info about the superuser and the admin in Installation->Additional Guides</a></li>
  <p>Please note that all entries in the .env file will not be the taken into account anylonger once you activated the admin extension.</p>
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
        <p>Always save a copy of your wallet-URL, Export2phone-QR or LNDhub for your own wallets in a safe place. LNbits CANNOT help you to recover them when lost.</p>
        </details>
      </li>
      <li>
        <details><summary>Wallet on your own funding source/node</summary>
        <p>Always save a copy of your wallet-URL, Export2phone-QR or LNDhub for your own wallets in a safe place. 
           You can find all LNbits users and wallet-IDs in your LNbits user manager extension or in your sqlite database. 
           To edit or read the LNbits database, go to the LNbits /data folder and look for the file called sqlite.db. 
           You can open and edit it with excel or with a dedicated SQL-Editor like <a href="https://sqlitebrowser.org/">SQLite browser</a>.

Also you can dump the wallets via cli and view every wallet within your database.

```
cd ~/app-data/lnbits/data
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

Try this [encoder](https://lnurl-codec.netlify.app/) from fiatjaf or [this one](https://lightningdecoder.com/). For to pay or check an LNURLp you can as well use [LNurlpay](https://wwww.lnurlpay.com)

</details>

<details><summary>Configure a comment that people see when paying to my LNURLp QR</summary>
  <p>When you create a LNURL-p, by default the comment box is not filled. That means comments are not allowed to be attached to payments.<p>
  <p>In order to allow comments, add the characters lenght of the box, from 1 to 250. Once you put a number there, 
     the comment box will be displayed in the payment process. You can also edit a LNURL-p already created and add that number.</p>

![lnbits-lnurl-comment.png](https://i.postimg.cc/HkJQ9xKr/lnbits-lnurl-comment.png)

</details>

<details><summary>Deposit onchain BTC to LNbits</summary>

There are multiple ways to exchange sats from onchain btc to LN btc (resp. to LNbits).

<details><summary>A - Via an external swap service</summary>

Other users that dont have access to your LNb its can use a swap service like [Boltz](https://boltz.exchange/), [FixedFloat](https://fixedfloat.com/), [DiamondHands](https://swap.diamondhands.technology/) or [ZigZag](https://zigzag.io/).
This is useful if you provide only LNURL/LN invoices from your LNbits instance, but a payer only has onchain sats so they will have to swap those sats first on their side. 

The procedure is simple: user sends onchain btc to the swap service and provides the LNURL / LN invoice from LNbits as destination of the swap. 

</details>

<details><summary>B - Using the Onchain and Boltz LNbits extension</summary>

Keep in mind that this is a separate wallet, not the LN btc one that is represented by LNbits as "your wallet" upon your LN funding source. This onchain wallet can be used also to swap LN btc to (e.g. your hardwarewallet) by using the LNbits Boltz or Deezy extension. If you run a webshop that is linked to your LNbits for LN payments, it is very handy to regularily drain all the sats from LN into onchain. This leads to more space in your LN channels to be able to receive new fresh sats.

*Procedure for those without a bitcoin hardware wallet:**

* Use Electrum or Sparrow wallet to create a new onchain wallet and save the backup seed in a safe place.
* Go to wallet information and copy the xpub.
* Go to LNbits - Onchain extension and create a new watch-only wallet with that xpub.
* Go to LNbits - Tipjar extension and create a new Tipjar. Select also the onchain option besides the LN wallet.
* Optional - Go to LNbits - SatsPay extension and create a new charge for onchain btc. You can choose between onchain and LN or both. It will then create    an invoice that can be shared.
* Optional - If you use your LNbits linked to a Wordpress + Woocommerce page, once you create/link a watch-only wallet to your LN btc shop wallet, the customer will have both options to pay on the same screen.

</details>

</details>
   
<details><summary>Payment details</summary>
When you receive a payment in LNbits, the transaction log will display only a resumed type of the transaction. 

![lnbits-tx-log](https://i.postimg.cc/gk2FMFG9/lnbits-tx-log.png)

In your transaction overview you will find a little green arrow for received and a red arrow for the funds that are sent.

If you click on those arrows, a details popup shows attached messages as well as the sender´s name if given.

</details>
 
<details><summary>Configure a name to appear within payments</summary>

In LNbits this is currently not possible to do - but to receive. This is only possible if the sender's LN wallet supports [LUD-18](https://github.com/lnurl/luds) (nameDesc) like e.g. [Open Bitcion Wallet - OBW](https://darthcoin.substack.com/p/obw-open-bitcoin-wallet) or [Blixt node](https://darthcoin.substack.com/p/getting-started-with-blixt-mobile) does. 

You will then see an alias/pseudonym in the details section of your LNbits transactions (click the arrows). Note that you can give any name there and it might not be related to the real sender´s name if your receive such.

![lnbits-tx-details.png](https://i.postimg.cc/yYnvyK4w/lnbits-tx-details.png)

</details>


<details><summary>Import your LNbits wallet in an app</summary>

Open your LNbits with the account / wallet you want to use, go to "manage extensions" and activate the LNDHUB extension.
Open the LNDHUB extension, choose the wallet you want to use and scan either the "admin" or "invoice only" QR, depending on the security level you want for that wallet.

You can use <a href="https://zeusln.app">Zeus</a> or <a href="https://bluewallet.io">Bluewallet</a> as wallet apps for a lndhub account whereby BW supports more than one such wallet. 

When doing this we recommend to as well set the LN network URI to the one of your own node. 
If your LNbits instance is Tor only, you also have to use theose apps with Tor activated. Also in this case you need to open the LNbits page through your Tor .onion address.

</details>

<details><summary>Error "unsupported hash type" when using a ypub in On-chain extension</summary>

If your LNbits instance is using python 3.10 it could be affected by [this issue](https://stackoverflow.com/questions/72409563/unsupported-hash-type-ripemd160-with-hashlib-in-python). Edit the `openssl.cnf` like described in the stackoverflow answer and restart your LNbits.

</details>

</details>

***

## Use cases of LNbits

<details><summary>LNbits for merchants</summary>

LNbits is a powerful solution for merchants, due to the easy setup with various extensions, that can be used for many scenarios.

If you run a webshop you might want to install the [Woocommerce Plugin](https://wordpress.org/plugins/lnbits-bitcoin-onchain-and-lightning-payment-gateway/). Please note that you also need the SatsPay Server extension installed in the wallet you connect your webshop to. If you would -next to bitcoin via lightning- also like to take onchain btc as a payment method you have to also add the onchain extension. 

Your waiters could be provided with the link to the TPOS Extension which will just let them take but not spend funds from this wallet.

You can find all extension repos and their setup guides/repos in the extensions section.

You can import the wallet to an app like Zeus or BlueWallet by scanning the invoice or admin QR from the LNDhub extension to see what is happening as you go or save the url to to the LNbits wallet your mobile homescreen. 

Have a look at this video walk-through on how to [set yourself up as a merchant](https://www.youtube.com/watch?v=nzSizjXli1U).


You can also find the LNbits [tools available for a small restaurant as well as a hotel described here by DarthCoin](https://darthcoin.substack.com/p/lnbits-for-small-merchants)

### NEW! LNbits flyer for merchants & builders

Want to hand over some basic info to a merchant or a building friend of yours ? 
We are very happy to announce our [flyer for everyone to use](https://github.com/lnbits/lnbits/wiki#new-lnbits-flyer-for-merchants--builders)

</details>


<details><summary>LNbits as an eduction tool in schools</summary>

There is a [beautiful student workbook](https://drive.google.com/file/d/1EPOIlq9wECGIpoOjD_Y4rCMDtFMlauLX/view?usp=drive_link) from [MiPrimer Bitcoin](https://twitter.com/MyfirstBitcoin_) that can be used to teach bitcoin theory. 

The practical part could be the second part of your course. You can use the [Powered by LNbits section](https://github.com/lnbits/lnbits/wiki/Powered-by-LNbits) to get inspired and also have a look at the [Tooling & Building Section](https://github.com/lnbits/lnbits/wiki/Tooling-&-Building-with-LNbits).

</details>


<details><summary>Swapping ⚡️LN BTC to a 🧡BTC address</summary>

LNbits has two swap extensions integrated: [Boltz](https://github.com/lnbits/boltz-extension) and [Deezy](https://github.com/lnbits/deezy)

For a merchant who uses LNbits to receive BTC payments through LN, this is very handy to move the received sats from LN channels into onchain wallets. It not only helps you HODLing but is also freeing up "space in your channels" so you are ready to receive more sats.

Boltz also has an option to set up an automated swap triggered by a certain amount received. 
For more explanation on Boltz see the Extensions section or [this Boltz link](https://medium.com/boltzhq/a-landmark-boltz-release-creating-lightning-channels-on-the-fly-%EF%B8%8F-94896854b681)

A tip: Send your LN to a wallet that has the Boltz Extension installed. When the amount is reached, LNbits will automatically swap it and send it to your configured onchain wallet (e.g. a hardware wallet). You can also use the Scrub Extension to automatically forward e.g. your donation sats from different wallets to this wallet. This will automate the stacking of sats tremendously.

</details>

<details><summary>Split / forward your funds to another ⚡️LN wallet (Prisms)</summary>

If you are using one wallet for your shop but would like your funds to end up in another LN wallet you
can forward those all with the [scrub extension](https://github.com/lnbits/scrub) automatically.
This is very powerful combined with the [split extension](https://github.com/lnbits/splitpayments) and the [boltz extension](https://github.com/lnbits/boltz-extension). 

Lets say a group of waiters get V4V tips to a common wallet, these payments can be splitted immediately (to a wallet-id, LNURLp, LNaddress or invoice-key) when they enter the wallet to separate wallets . From there each could install the scrub extension and auto-forward their part immediately to another wallet (LNURLp or LNaddress). 
Also you could forward it with the Deezy or Boltz extension as onchain btc to e.g. a hardware-wallet, when a certain amount is met, see bulletpoint before this one. Boltz even lets you set a threshold, when this swap should be done.

IMPORTANT: 
- If you split to a LNURLp or LNaddress through the LNURLp extension make sure your receipients allow comments ! Split&Scrub add a comment >30 to your transaction - and if it is not allowed, the split/scrub will not take place. So set them to at least 100
- Make sure the LNURLp / LNaddress of the receipient has its min-Sats very low (1 sat). If the wallet does not belong to you you can [check with a Decoder](https://lightningdecoder.com/), if that is the case already.
- Yes, there is fees - internal and external! Updating your own wallets on your own instance will not cost any fees but sending to an external instance will. Please notice that you should therefore not split/scrub up to 100% if you send to a wallet that is external (leave 1-2% reserve for routing fees!). External fees are deducted from the individual payment percentage of the receipient, see pics.

<img width="1148" alt="Bildschirm­foto 2023-05-01 um 22 14 36" src="https://user-images.githubusercontent.com/63317640/235527508-9d846d00-19ce-4225-83ee-3085f605f26f.png">
<img width="1402" alt="Bildschirm­foto 2023-05-01 um 22 17 52" src="https://user-images.githubusercontent.com/63317640/235527511-c08c292c-ee05-484a-8f7b-28b469b40547.png">


See this guide for a long description on how [Lightning Prisms](https://bitkarrot.substack.com/p/lightning-prisms-with-lnbits) work.

</details>

<details><summary>Voucher</summary>

**Printed voucher links or tipping cards**

To generate voucher you will need LNbits to be available in clearnet. Please consider running your own LNbits instance for this.

LNURL-w are strings that represent a faucet-link to a wallet. By scanning it, everyone will be able to withdraw sats from it. A LNURL-w can be either a QR that leads to a static link or to one that responds with new invoices every time it is scanned (click "no assmilking"). You can create these QR by adding the LNURLw extension and generate the voucher type you need.

Voucher can as well be printed directly from LNbits. After you created it, click the "eye" next to the link. By pressing the printer-button you print the plain QR but you could as well integrate it into a nice tipping card or voucher template by choosing "Advanced voucher" -> "Use custom voucher design". We collected some designs as well as templates to make your own ones under [this LNbits voucher video-guide](https://youtu.be/c5EV9UNgVqk). You will be able to create and print as much voucher as you like with it. Happy orange pilling!

Note that your LNbits needs to be reachable in clearnet to offer vouchers to others.

LNURL has a fallback scheme, so if scanned by a regular QR code reader it can default to a URL. LNbits exploits this to generate an instant wallet using the [LNURL-withdraw](https://github.com/btcontract/lnurl-rfc/blob/master/lnurl-withdraw.md).

![68747470733a2f2f692e696d6775722e636f6d2f4350424b4849762e706e67](https://user-images.githubusercontent.com/63317640/232842916-7ad1b818-7de8-4423-b338-b4be268ead13.png)

Using ```lnbits.com/?lightning="LNURL-withdraw``` will trigger a withdraw that builds an LNbits wallet. Example use would be an ATM, which utilises LNURL, if the user scans the QR with a regular QR code scanner app, they will still be able to access the funds.

</details>

<details><summary>NFC Cards, Badges, Rings etc.</summary>

**Creating a NFC card for a wallet**
To generate links for your cards you will need LNbits to be available in clearnet. Please consider running your own LNbits instance for this.

Note that not [all wallets, that support NFC](https://darthcoin.substack.com/p/lightning-wallets-comparison?s=r) do also [support boltcard NFC](https://www.boltcard.org/).

On top to just printing voucher for your wallet you can also [write these LNURLw to a simple NFC card from on NTAG216](https://youtu.be/CQz1ILcK0PY) by not clicking the printer but the NFC symbol on android/chrome and tapping your card against the device. This will enable the cardholder to directly spend those sats at a TPOS, POS or wallet-app another one uses that can handle lightning payments via NFC.

If you run an event and want to hand out bigger amounts of cards with simple voucher links on consider this [NFC-brrr batch tool](https://nfc-brrr.com/) as well as using NTAG424 cards, so that your customers can rewrite them later with an own wallet and the boltcard service (see ff).

For bigger amounts the Boltcard-Extension should be used. It will generate a link that sends a new invoice every time it is used for payments and keeps track too if the allowed card-ID is redeeming funds. Hence the setup of Boltcards is a bit safer but it needs some additional tools. You can find [further infos on creating or updating boltcards here](https://plebtag.com/write-tags/)

[Set up your own Boltcard Hub Server](https://www.youtube.com/watch?v=Q5Iw7d6xVGA) to run your Boltcards

**VERY IMPORTANT **
Do not, we repeat, do NOT delete your card/.json file or even the complete wallet with the keys unless your card is either physically destroyed or already overwritten!! You will need those keys to rewrite the card. If you lose them your card would be fixed to that forever.

** Resources - NFC & LNbits **

 [FOSS Boltcard](https://www.boltcard.org)
 [PlebTag (infos, Lasercards, Badges)](https://www.plebtag.com)
 [Lasercards](https://www.lasereyes.cards)
 [Bitcoin Ring](https://www.bitcoin-ring.com)
 [Badge](https://github.com/taxmeifyoucan/HCPP2021-Badge)
 [Powered by LNbits examples](https://github.com/lnbits/lnbits/wiki/Powered-by-LNbits)

</details>

***

## Developing with LNbits

<details><summary>Topics on developing with and for lnbits</summary>

General help and a [list of services, libraries and development tools for LNURL can be found here](https://github.com/fiatjaf/lnurl-rfc#services).

As a funding source take a look at <a href="https://lightningpolar.com/">Polar</a> if you want to spin up a Lightning Network dev environment.

![proxy-image](https://user-images.githubusercontent.com/63317640/230721765-4a738783-e241-4f1b-9104-02f2bd0222f3.jpg)

If you need help you can contact the LNbits dev team via the LNbits [Telegram group](https://t.me/lnbits).
<details><summary>Testing</summary>
This project has unit tests that help prevent regressions. Before you can run the tests, you must install a few dependencies:

```
bash
poetry install
npm i
```

Then to run the tests:

```
bash
make test
```

Run formatting:

```
bash
make format
```

Precommit hooks
=====

This ensures that all commits adhere to the formatting and linting rules.

```bash
make install-pre-commit-hook
```

Run mypy checks:

```
bash
poetry run mypy
```

Run everything:

```
bash
make all
```

</details>

<details><summary>Your own extension</summary>

Anyone can create an extension by following the [example extension](https://github.com/lnbits/example) and [making extensions](https://github.com/lnbits/lnbits/blob/main/docs/devs/extensions.md) dev guide.

Start off by copying the [extensions example](https://github.com/lnbits/example) into your own repo or find an extension that is similar to your approach and you want to change. We will explain the process starting off from the example but rather want to encourage you to take an existing one. Before you start also check [this guide](http://docs.lnbits.org/guide/extension-install.html) in textform or [this video from Ben](https://www.youtube.com/watch?v=98VYC99s770&t=295s).

```
sh
cp -r lnbits/example lnbits/mysuperplugin # Let's not use dashes or anything; it doesn't like those.
cd lnbits/mysuperplugin
find . -type f -print0 | xargs -0 sed -i 's/example/mysuperplugin/g' # Change all occurrences of 'example' to your plugin name 'mysuperplugin'.
```

- make sure your docker image is up to date
- if you are on macOS and having difficulty with 'sed', consider `brew install gnu-sed` and use 'gsed':
`find . -type f -print0 | xargs -0 gsed -i 's/example/mysuperplugin/g'`

Going over the example extension's structure:
* `views_api.py`: This is where your public API would go. It will be exposed at "$DOMAIN/$PLUGIN/$ROUTE". For example: https://legend-lnbits.com/mysuperplugin/api/v1/tools.
* `views.py`: The `/` path will show up as your plugin's home page in lnbits' UI. Other pages you can define yourself. The `templates` folder should explain itself in relation to this.
* `migrations.py`: Create database tables for your plugin. They'll be created automatically when you start lnbits.


If you do not plan to push your extension to LNbits official repo you can just add a manifest.json inside your extensions and add this info to the extension manifests inside your lnbits. 

```
{
    "repos": [
        {
            "id": "nameofyourextension",
            "organisation": "yourcompany",
            "repository": "nameofyourextensionrepo"
        }
    ]
}
```

If you want to get your extension vetted later on, clone it to lnbits/extensions and work on it there.
If the naming turns out to be not possible to save (name conflicts) clone the extension repo and create a link like this:

```
   - ln -s /Users/my-user/git-repos/my-extension-repo/ /Users/my-user/git-repos/lnbits/lnbits/extensions/myextension
````

Each extension has a unique ID. It should be the same as the name of the extension dir and the name that you see in the URL when you are using the extension e.g. http://127.0.0.1:5000/lnurlp/?usr=a2f52f9b396249c7a561f8917a5b2dbd where the ID is a lnurlp.
It is recommended for the ID to be alphaumeric only (no -, _, . etc).
The repo name is recommended to be the same as the extension ID for a better overview, but it is not mandatory.


You dont need a zip or filehash if you dont want to deploy it to official LNbits extentensions.json repo.
If you do want to add it to LNbits you will need to create a release and [hash it](https://emn178.github.io/online-tools/sha256_checksum.html) 
If its not ment to get released with LNbits you can just update the hash property in your own extension.json.

Please also include the api-request parameters at least in your readme, especially for those, that will not be included into the LNbits repo.

... This document is a work-in-progress. Send pull requests if you get stuck, so others don't.


**Adding new dependencies**

DO NOT ADD NEW DEPENDENCIES. Try to use the dependencies that are availabe in `pyproject.toml`. Getting the LNbits project to accept a new dependency is time consuming and uncertain, and may result in your extension NOT being made available to others. 

If for some reason your extensions must have a new python package to work, and its nees are not met in `pyproject.toml`, you can add a new package using `venv`, or `poerty`:

```
$ poetry add <package>
# or
$ ./venv/bin/pip install <package>
```

**But we need an extra step to make sure LNbits doesn't break in production.**
Dependencies need to be added to `pyproject.toml` and `requirements.txt`, then tested by running on `venv` and `poetry` compatability can be tested with `nix build .#checks.x86_64-linux.vmTest`.

**SQLite to PostgreSQL migration**

LNbits currently supports SQLite and PostgreSQL databases. There is a migration script `tools/conv.py` that helps users migrate from SQLite to PostgreSQL. This script also copies all extension databases to the new backend.

**Adding mock data to `mock_data.zip`**


**Running migration locally**

You will need a running postgres database.

**Create lnbits user for migration database**

```
console
sudo su - postgres -c "psql -c 'CREATE ROLE lnbits LOGIN PASSWORD 'lnbits';'"
```

**Create migration database**

```
console
sudo su - postgres -c "psql -c 'CREATE DATABASE migration;'"
```

**Run the migration**

```
console
make test-migration
sudo su - postgres -c "psql -c 'CREATE ROLE lnbits LOGIN PASSWORD 'lnbits';'"
````

**Clean migration database afterwards, fails if you try again**

```
console
sudo su - postgres -c "psql -c 'DROP DATABASE IF EXISTS migration;'"
```

</details>

<details><summary>Websockets</summary>

`websockets` are a great way to add a two way instant data channel between server and client. 

LNbits has a useful in built websocket tool. With a websocket client connect to (obv change `somespecificid`) `wss://legend.lnbits.com/api/v1/ws/somespecificid` (you can use an online websocket tester). Now make a get to `https://legend.lnbits.com/api/v1/ws/somespecificid/somedata`. 

You can send data to that websocket by using `from lnbits.core.services import websocketUpdater` and the function `websocketUpdater("somespecificid", "somdata")`.


Example vue-js function for listening to the websocket:

```
initWs: async function () {
    if (location.protocol !== 'http:') {
        localUrl =
          'wss://' +
          document.domain +
          ':' +
          location.port +
          '/api/v1/ws/' +
          self.item.id
      } else {
        localUrl =
          'ws://' +
          document.domain +
          ':' +
          location.port +
          '/api/v1/ws/' +
          self.item.id
      }
    this.ws = new WebSocket(localUrl)
    this.ws.addEventListener('message', async ({data}) => {
      const res = JSON.parse(data.toString())
      console.log(res)
    })
},
```

You can also find a [webhook-library / examples here](https://github.com/blakejakopovic/lightning_rs_webhook/tree/master/examples/lnbits)

    register_killswitch() and unregister_killswitch(): These functions are responsible for starting and stopping a background task called killswitch_task(). The task periodically checks the LNbits status manifest for a killswitch signal and switches to the VoidWallet if the killswitch is triggered.

    register_watchdog() and unregister_watchdog(): These functions are responsible for starting and stopping a background task called watchdog_task(). The task monitors the LNbits balance and node balance and switches to the VoidWallet if a specific balance delta is reached.

    register_task_listeners(): This function registers an invoice listener queue for core tasks. Incoming payments in this queue trigger signals sent to other extensions and fulfill other core tasks, such as dispatching webhooks.

    wait_for_paid_invoices(): This function is an infinite loop that waits for paid invoices in the invoice_paid_queue. It dispatches events to all extensions, sends webhooks, and handles balance notifications.

    dispatch_api_invoice_listeners(): This function emits events to invoice listeners subscribed from the API. It sends invoice paid events to the specified channels.

    dispatch_webhook(): This function dispatches a webhook to the specified webhook URL using the httpx library. It sends a POST request with payment data as JSON and marks the webhook status based on the response.

    mark_webhook_sent(): This function updates the webhook status of a payment in the database.

</details>

<details><summary>API reference</summary>

[Open Swagger API docs page](https://legend.lnbits.com/docs)

</details>

LNbits is beta, for responsible disclosure of any concerns please contact [lnbits@pm.me](mailto:lnbits@pm.me)

</details>

***

[LNbits Documentation](https://github.com/lnbits/lnbits/wiki/LNbits-Documentation) | [LNbits Extensions](https://github.com/lnbits/lnbits/wiki/LNbits-Extensions) | [Tooling & Building with LNbits](https://github.com/lnbits/lnbits/wiki/Tooling-&-Building-with-LNbits) | [Powered by LNbits](https://github.com/lnbits/lnbits/wiki/Powered-by-LNbits) | [Tutorials and Guides](https://github.com/lnbits/lnbits/wiki/Tutorials-and-Guides)
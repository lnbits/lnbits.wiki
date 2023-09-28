LNbits has all sorts of [open APIs](https://legend.lnbits.com/docs) and tools to program and connect to a lot of different devices for a gazillion of use-cases. 

When you are new to building start with this [MakerBits presentations from Ben Arc](https://www.youtube.com/channel/UCZhKfzK6_KWZ-CFC2wXQVBw/videos) about building gadgets based on LNbits. 

Come to the [Makerbits Telegram Group](https://t.me/makerbits) if you need help with a project - we got you! 

![230720575-14365092-cbd4-46f7-a24a-3cc85bc81050](https://user-images.githubusercontent.com/63317640/236644999-140823cd-816f-4bde-beeb-cfc394e96499.png)


***

| [Nostr Signing Device](https://github.com/lnbits/lnbits/wiki/Tooling-&-Building-with-LNbits#nostr-signing-device) | [Archade Machine](https://github.com/lnbits/lnbits/wiki/Tooling-&-Building-with-LNbits#arcade-machine) | [Gerty](https://github.com/lnbits/lnbits/wiki/Tooling-&-Building-with-LNbits#gerty) | [Nostr Zap Lamp](https://github.com/lnbits/lnbits/wiki/Tooling-&-Building-with-LNbits#zap-lamp) | [ATM](https://github.com/lnbits/lnbits/wiki/Tooling-&-Building-with-LNbits#atm) | [LNPoS](https://github.com/lnbits/lnbits/wiki/Tooling-&-Building-with-LNbits#lnpos-terminal) | [Lightning Piggy](https://github.com/lnbits/lnbits/wiki/Tooling-&-Building-with-LNbits#lightning-piggy) | [Hardware Wallet](https://github.com/lnbits/lnbits/wiki/Tooling-&-Building-with-LNbits#hardware-wallet) | [Bitcoin Switch](https://github.com/lnbits/lnbits/wiki/Tooling-&-Building-with-LNbits#bitcoin-switch) | [Vending machine](https://github.com/lnbits/lnbits/wiki/Tooling-&-Building-with-LNbits#vending-machine) | [Bolty](https://github.com/lnbits/lnbits/wiki/Tooling-&-Building-with-LNbits#bolty) | [Nerdminer](https://github.com/lnbits/lnbits/wiki/Tooling-&-Building-with-LNbits#Nerdminer) | [Bitcoin Ticker](https://github.com/lnbits/lnbits/wiki/Tooling-&-Building-with-LNbits#bitcoin-ticker) | [BTClock](https://github.com/lnbits/lnbits/wiki/Tooling-&-Building-with-LNbits#btclock) | [Lora and Mesh Networking](https://github.com/lnbits/lnbits/wiki/Tooling-&-Building-with-LNbits#lora) | 

| [HELPERS & RESOURCES](https://github.com/lnbits/lnbits/wiki/Tooling-&-Building-with-LNbits#resources) | 

***

NEW! LNbits flyer for merchants & builders

Want to hand over some basic info to a merchant or a building friend of yours ? 
We are very happy to announce our [flyer for everyone to use](https://github.com/lnbits/lnbits/wiki#new-lnbits-flyer-for-merchants--builders)


***

**IMPORTANT:**

* LNbits works based on the LNURL protocol which requests are valid in two forms: either as https:// clearnet link (no self-signed certificates allowed) or as http:// v2/v3 onion link. To offer LNbits services like LNURLp/w QR codes or NFC Cards, that can be used in the wild, you will need to open LNbits to clearnet (https).
* Only use DATA-Cables to power your esp32. Not all cables support data in addition to powering the esp. You wouldnt be the first if the cable that came with the esp is a power-only one 
* Make sure to not use a USB-Hub with other devices attached. This _can_ lead to weird effects that are hard to debug (e.g. not starting or stopping).
* To realize esp projects with a MacOS you will need an **UART Bridge Driver**. If you have problems with the driver on Mac or Linux systems, you can find those [here](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads) or, if a TTGO Display is involved [this one](https://www.wch.cn/downloads/CH34XSER_MAC_ZIP.html). If you are on windows and have problems connecting make sure to [download the OLD version 11.1.0](https://ereignishorizont.xyz/wp-content/uploads/2023/02/CP210x_Universal_Windows_Driver-v.11.1.0.zip) because the newer one is not working!
You can also find a [serial terminal here to check your connection](https://www.serialterminal.com) - set to baudrate 115200.
* Though it is way more comfortable to use Platform.io (e.g. dependencies are installed automatically) we recommend using Arduino for everyone new to building.
* TT-Go Display S3: The colour of the tab of the screen protector film tells you which controller exactly (ST7735_redtab, ST7735_blacktag, ST7735_greetab, greentab128, ..) has been used to build it. Keep it to be able to debug if you programm yourself and the screen does not display graphics correctly, e.g. colours wrong, mirrored images, or stray pixels at the edges. If you ever need to do this, there is an epic guide on [adjusting for different displays](https://github.com/lnbits/fossa/tree/main/libraries/TFT_eSPI)
* Always use lowercase ```lnurl239xx``` instead of ```LNURLl239xx```
* Adding ```lightning:```lnurl1234xyz will create a QR that requests to open the users wallet for this invoice on scan (last installed lightning app on iOS, setting in Android)
* If you are [flashing an esp32 via web will only work with these browsers](https://caniuse.com/web-serial) (TL:DR Chrome, Edge & Opera).
* Please note this [PIN-OUT reference](https://randomnerdtutorials.com/esp32-pinout-reference-gpios/) for the esp 
* When you use FOSSoftware or FOSGuides pls always link the author. Everyone loves to watch their baby grow and it also initiates a building chain that is quite awesome to watch :)


***


## NOSTR Signing Device

[This very cheap off the shelf nostr signing device](https://github.com/lnbits/nostr-signing-device) is designed to work with Lilygos [Tdisplay](https://www.aliexpress.com/item/33048962331.html). Install it onto your ESP32 with [this installer](https://lnbits.github.io/nostr-signing-device/installer/). For connection to a Mac make sure to have a UART Bridge installed (see Important section ☝️).

For use with the horse browser extension https://github.com/fiatjaf/horse. The extension for Chrome can be downloaded [here](https://chrome.google.com/webstore/detail/horse/ogdjeglchjlenflecdcoonkngmmipcoe)

Have a look at [this tweet](https://twitter.com/arcbtc/status/1635358422781808640) from Ben on how to set it up and use it.
If you speak german also [this video](https://www.youtube.com/watch?v=pt31XJQuGIE&feature=youtu.be) might help you.

Data is sent to/from the Signing Device over webdev Serial, not the most secure data transmission method, but x1000 better than storing the privatekey on a computer. Clients could support sending to the device directly.

<img width="293" alt="Bildschirm­foto 2023-03-17 um 21 17 24" src="https://user-images.githubusercontent.com/63317640/226027224-08ef82c5-2003-410c-af48-3efe06b249a5.png">

IMPORTANT: The derivation key is according to NIP-06 m/44'1237'/0`/0/0
As you see we are using the account number 0 (0'). This is very important if you need to restore your account/s.

## Arcade machine

Build your own lightning powered arcade console games machine using the LNbits [Bitcoin Switch](https://github.com/lnbits/lnbits/wiki/Tooling-&-Building-with-LNbits#bitcoin-switch---turn-things-on-with-bitcoin) with [this kit from the LNbits shop or build your own](https://shop.lnbits.com/product/lnbits-arcade-console-games-machine-kit-with-bitcoin-lightning-payments).

<img width="299" alt="Bildschirm­foto 2023-03-17 um 21 20 04" src="https://user-images.githubusercontent.com/63317640/226028256-511eb4b9-9790-4f2e-9995-a9253cbede11.png">

## zap-lamp

Get a visual Zap! when someone zaps your or anyone on Nostr.

<img width="299" alt="Bildschirm­foto 2023-03-17 um 21 20 04" src="https://github.com/lnbits/nostr-zap-lamp/raw/main/img/lamp.jpg">

* Show a signal when a zap is sent to one or all nostr npubs
* Background brightness control
* Easily configure to use your own nostr relay
* Easy configuration to work with any npub

https://github.com/lnbits/nostr-zap-lamp


## Gerty 

Your personal bitcoin assistant!
Gerty made by [Black Coffee](https://github.com/blackcoffeexbt) will keep you updated on all things related to the Bitcoin network. Gerty is connected to your own LNbits or the [demo LNbits instance](http://legend.lnbits.com/) and displays what you configured it to show in the [Gerty extension](https://github.com/lnbits/gerty).

What does Gerty show?

- Current block height
- A list of Satoshi's quotes from bitcointalk.org
- Your LNbits wallet balance
- An onchain dashboard
- A lightning dashboard
- A mining dashboard
- Current Bitcoin price in your preferred currency
- Website status check
- Mempool fees [coming soon]
- Samourai Whirlpool dashboard [coming soon]


Gerty can run from it’s internal battery or can be powered via a USB-C connection and will update at regular intervals chosen by also you.
You can get the kit [from the LNbits shop](https://shop.lnbits.com/product/gerty-a-bitcoin-assistant) or build your own.
Hardware-Requirements and setup can be found in a [separate repo](https://github.com/lnbits/gerty-hardware).

![226032862-677c3d95-60e0-493b-9c0e-622f03aaf613](https://user-images.githubusercontent.com/63317640/236645436-5be922b8-ffc0-41f7-93ce-389151caebf4.png)


## ATM 

Deposit and withdraw in your shop or meetup!
The ATM has two versions, one for coins only and one for coins + papershitcoins. 

### Coins only
 
This is a do-it-yourself project consisting of a mini-computer (Raspberry Pi Zero), a coin acceptor, a display, a 3D printed case, and a Bitcoin Lightning wallet as a funding source. It exchanges fiat coins for valuable Bitcoin Lightning ⚡ Satoshis. 

The user can pick up the Satoshis via QR code (LNURL-withdraw) on a mobile phone wallet. It works with LNbits as well based on BTCPay server, LNTXBOT is not longer an option. You can get the components as individual parts and build the case yourself e.g. from [Fulmo](https://www.Fulmo.org) who also made a [guide](https://blog.fulmo.org/the-lightningatm-pocket-edition/) on it. The code can be found on [the ATM github project page](https://github.com/21isenough/LightningATM) and needs to be run with the extension LNURLdevice->POS.

![readme_atm_pv](https://user-images.githubusercontent.com/63317640/235769192-076a3df4-8636-4fb8-baeb-7815c621c01f.png)


### Big (FOSSA) ATM 

The Fossa needs to be run with the extension LNURLdevice->ATM. Please be aware that [the Fossa ATM uses another code base](https://github.com/lnbits/fossa/).
[Black Coffee](https://github.com/blackcoffeexbt) made a [nice enclosure for the Fossa ATM](https://github.com/blackcoffeexbt/fossa/tree/feature/wt32-sc01-case/3DPrints)

<img width="345" alt="Bildschirm­foto 2023-01-22 um 02 43 37" src="https://user-images.githubusercontent.com/63317640/213896938-610fe4d8-1af1-45e7-845d-ca9084b426ae.png">

If you have questions on building the Fossa please check the github or come to the [makerbits group](https://t.me/makerbits).
  
Be creative with the casing !


![photo_2023-06-29_00-37-05](https://github.com/lnbits/lnbits/assets/63317640/0e200b2b-50f9-401d-a6f4-4f85f80b5b35)

https://github.com/lnbits/lnbits/assets/63317640/a05e7cc7-be30-4d2c-bd99-cd979c937630


### The Bat-ATM 🦇

[Check this out](https://github.com/cos-it-is/TheBAT)

The wonderful [Leigh](https://twitter.com/cutthepretence) has made this fun ATM. You can [support the development here](https://geyser.fund/project/thebatlightningatm).

![F3kXTUXW0AAtS1c](https://github.com/lnbits/lnbits/assets/63317640/aab46ac2-ed97-4661-a519-8560c4823a50)


## LNPoS Terminal

There are a few devices for this section. Let´s start with the offline terminal. The LNpos is a self-sufficient point of sale terminal which allows offline onchain payments and an offline Lightning ATM for withdrawals. Free and open source software, free from intermediaries, with integrated battery and WLAN. You can get the 3D print as well as the whole kit from [the LNbits shop](https://shop.lnbits.com/product/lnbits-bitcoin-hardware-wallet) or [build the LNpos from your own hardware](https://lnbits.github.io/lnpos/installer/). 
If this doesnt work right away check this [guide on each single step](https://ereignishorizont.xyz/lnpos/en/).

It allows:
* LNPoS Online interactive Lightning payments
* LNURLPoS Offline Lightning Payments. Passive interaction, sharing a secret as evidence
* OnChain For onchain payments. Generates an address and displays a link for verification
* LNURLATM Offline Lightning Payouts. Generates LNURLw link to do withdrawals

You might ask yourself how it is possible to handle payments offline ? 
There is a checksum displayed as a pin. This pin is only presented to the buyer after payment. If the buyer reads the seller´s pin, it is a confirmation that the payment has been received by the node. TL:DR: So the trick is, that the PoS can be offline if the buyer is online :D

![lnpos](https://user-images.githubusercontent.com/63317640/236645527-b797a43f-d38e-41e2-aa1b-498418b19ee3.png)

If you are using a T-Display you can [find a tutorial here](https://www.youtube.com/watch?v=rOmO3GhsPts&embeds_euri=https%3A%2F%2Ftwitter.com%2F&feature=emb_logo).

Have a look also at the [TinyPoS solution](https://github.com/ccadic/LN-TinyPOS) - a LNPoS on a keychain :)

There also is a [version](https://github.com/arcbtc/M5StackSats) for the [M5Stack](https://m5stack.com/products/face).

![Bildschirmfoto 2023-05-10 um 21 02 46](https://github.com/lnbits/lnbits/assets/63317640/5caa5a35-b77c-4b60-b67f-abe679863cda)

    
### POS with NFC 

We cannot provide a guide for this online-PoS version atm but we can hand you links on where to buy the right model (pls also look yourself for other vendors)
All that is for sure is you need an app for the printing function and chrome browser (for web-nfc).
We can though hand you the libraries and some general guides linked within [Resources](https://github.com/lnbits/lnbits/wiki/Tooling-&-Building-with-LNbits#resources).

[AliExpress](https://www.alibaba.com/product-detail/Telpo-Android-11-smart-mobile-takeaway_1600249834480.html?spm=a2700.galleryofferlist.normal_offer.d_title.1dad2a9aIhKBVp&s=p)

[Amazon](https://www.amazon.co.uk/HUIOP-Terminal-Handheld-Communication-Touchscreen/dp/B0BVLM8SHM)

[Here you can see it in action](https://twitter.com/onthebrinkie/status/1582778857261654018)


<img width="254" alt="Bildschirm­foto 2023-03-31 um 20 01 36" src="https://user-images.githubusercontent.com/63317640/229195810-bffa8be6-af38-47bd-b417-46cac87a3a68.png">


**VERY IMPORTANT **
If you set up a boltcard for this do not, we repeat, do NOT delete your card/.json file or even the complete wallet with the keys unless your card is either physically destroyed or already overwritten!! You will need those keys to rewrite the card. If you lose them your card would be fixed to that forever.


## Lightning Piggy

![Bildschirmfoto 2023-07-30 um 19 55 59](https://github.com/lnbits/lnbits/assets/63317640/2e73150f-d919-41f3-a30b-e0a3ec541fc8)

The [Lightning Piggy](https://github.com/LightningPiggy/lightning-piggy) helps your kid saving. 
It comes with an own [webinstaller](https://www.lightningpiggy.com/build/) that just works on the browsers that are mentioned in the important section.


## Hardware Wallet

Build your own, stack harder!
The hardwarewallet is a very cheap solution for builders. The projects´ [code and installation instructions for the LNbits hardware wallet can be found on github](https://github.com/lnbits/hardware-wallet).

![hwwallet](https://user-images.githubusercontent.com/63317640/236645509-c51e8706-1012-45f4-9894-d91b421cf2ee.png)

    
## Bitcoin Switch 

Turn things on with bitcoin!
Candy dispenser, vending machines (online), grabbing machines, jukeboxes, bandits and [all sorts of other things have already been build with LNbits tools](https://github.com/lnbits/lnbits/wiki/Powered-by-LNbits). 
Link to the [Bitcoin Switch Github Repo](https://github.com/lnbits/bitcoinSwitch) and the most detailed guide around from [Axel](https://ereignishorizont.xyz/bitcoinswitch) that also has a guide for a small plebtag-version for 5l keks driven by a linear motor.
The official [webinstaller can be found here](https://bitcoinswitch.lnbits.com/).

If you want to build a beertap see different sort of codes in 👇 Resources.

![lnbits-btc-switch.png](https://i.postimg.cc/G37g2pdf/lnbits-btc-sw-itch.png)

NOTE: Make sure to read the important section ☝️ at the beginning of this page. 

If you need an offline-version standing in the wild, see the next chapter.
    
## Vending machine 

This code works similar to the LNpos (offline). Note that the [setup-video for the vending machine](https://www.youtube.com/watch?v=Fg0UuuzsYXc&t=762s) misses the new way of installing it via the new LNURL device extension. The [vending machine project code resides on github](https://github.com/arcbtc/LNURLVend).
A more up-to-date version would be [this one from Axel](https://ereignishorizont.xyz/offlinelnswitch/en/).

<img width="750" alt="Bildschirm­foto 2023-02-16 um 15 38 00" src="https://user-images.githubusercontent.com/63317640/219394902-49e56280-4bb8-487b-a110-595fad102d83.png">


A few links where you can buy such
- https://www.alibaba.com/product-detail/Mini-Hotel-Vending-Machine-Vending-Dispenser_10000001920125.html?fromMSite=true
- https://www.alibaba.com/product-detail/QR-code-wall-mounted-vending-machine_1600449178118.html?fromMSite=true
- https://www.alibaba.com/product-detail/24-Hours-Service-Smart-No-Cash_1600260275661.html?fromMSite=true



***

## More Fun Projects

These do not use LNbits but the same hardware that we use and are incredibly interesting. If you wonder, if you can use another esp-type please check this [comparison table of different esps](https://gist.github.com/sekcompsci/2bf39e715d5fe47579fa184fa819f421)

### A watch - but cooler
An open source watch based on an esp32 sounds fun to you?
There is an [open sourced version called watchy](https://watchy.sqfmi.com/) you can also buy readymade. It also has an open source [SDK Kits](https://github.com/LeeHolmes/watchysim) to develop own watch faces.
You can find another watch [here](https://github.com/dmcarrington/bitwatch) that actually is a stealth hardware wallet.

### Bolty 

A Boltcard Provisioning Device!
You can write your card either with the Bolt Card Wallet or the Bolt Card App.
Also you can do a device yourself (based on an esp32) that can write Boltcards.

<img width="333" alt="Bildschirm­foto 2023-05-06 um 00 26 36" src="https://user-images.githubusercontent.com/63317640/236578647-ab218bbc-df89-4f70-b97f-594bcec11647.png">

[Watch a video tutorial here](https://youtu.be/Iiq4ua5mB2k)

[Github-Code for Arduino can be found here](https://github.com/bitcoin-ring/Bolty) and [here the binaries](https://ereignishorizont.xyz/bolty/) for the [esptool-js](https://espressif.github.io/esptool-js/). 
Please note that the upload via Arduino or platform.io is not recommended and will possibly not work. 
If you can make the Arduino Library work for the NFC Module PN532 which you wiil find 👇🏼 in Resources you´re sort of a hero. Get your Bounty here if you made it https://geyser.fund/project/boltcard

**VERY IMPORTANT ** If you set up a boltcard for this do not, we repeat, do NOT delete your card/.json file or even the complete wallet with the keys unless your card is either physically destroyed or already overwritten!! You will need those keys to rewrite the card. If you lose them your card would be fixed to that forever.

![photo_2023-05-18_20-29-43](https://github.com/lnbits/lnbits/assets/63317640/ab2b982a-a1b1-4c7a-b9e0-ebf606d2f6e3)

```
1. Download bolty_binaries.zip and unzip it
2. connect ESP32 (TTGO) to the computer
3. open the page https://espressif.github.io/esptool-js/
4. select "Connect", set the correct connection / COM port and press "Connect".
5. select "Choose File" and choose the file 0x1000_bootloader.bin from the folder.
6. select "Add File", set flash address 0x8000, "Select File" and select 0x8000_partitions.bin
7. repeat this for the remaining three (firmware, spiffs, boot_app0)
8. select "Program" => the ESP32 is flashed. "Leaving..." means it is done! 9.
9. now press the reset button once or remove the ESP32 from the power supply once.
10. the Bolty is now reachable via Wifi, Access Point = SSID : Bolty / Password : wango123
11. in the browser enter the IP 192.168.4.1, this should bring up the Bolty website
12. for the setup it asks for a username and password: "bolty" for both
```

### Nerdminer

[Mining on an TTGO T-Display S3](https://twitter.com/bitdov/status/1645170631317630976) is a thing 😅
You can find the [GitHub of the newest version from Bitmaker](https://github.com/BitMaker-hub/NerdMiner_v2/tree/master) and there also is a [Nerdminer Pool](https://twitter.com/BitMaker_/status/1685604196010057728).

You should in this case flash the esp with [Bitmakers own web-flasher](https://bitmaker-hub.github.io/diyflasher/) on Edge, Chrome or Opera. Try Edge first when you are on iOS. 

NOTES: 
- If you get into trouble and it doesnt work properly try flashing the last file first and only afterwards the other three.
- Make sure to bookmark the IP-address that is shown after installation when opening the webinterface for the first time. This is your future dashboard showing your mining process.
- If the esptool flashing website doesnt work you can also try [this tool](https://valerio-vaccaro.github.io/diyflasher/)
- If this also doesnt work please joing the [Nerdminer Telegram Group of Bitmaker for Troubleshooting](https://t.me/+nnMS3L_DJWZhMTg0)

<img width="443" alt="Bildschirm­foto 2023-05-06 um 00 27 49" src="https://user-images.githubusercontent.com/63317640/236578723-8684b0e9-df94-426a-aa52-693917a91b1a.png">

Be creative with the casing and check [this](https://twitter.com/BitMaker_/status/1652685642768302080) or [that one](https://twitter.com/Silexperience/status/1704955176002494694) for inspiration :) There also are some cases ready for print on [Thingiverse](https://www.thingiverse.com/search?q=nerdminer&page=1&type=things&sort=relevant).

Expect to find a block within 1 Trillion Years !

![photo_2023-05-14_21-37-22](https://github.com/lnbits/lnbits/assets/63317640/ebf072cc-9c53-45e7-bec5-7ceaf3eff476)


There now also is a [solar-powered version](https://twitter.com/Silexperience/status/1669080686953652231) 
and a [19" 1U Mining RACK PCB](https://www.tindie.com/products/electronictrik/rack-1u-nerdminer/).

### Bitcoin Ticker

[In this repo](https://github.com/v0l/BitClock) you can find an e-Paper Bitcoin trading/stats display.

[Egge also made a lamp](https://github.com/Egge7/BitcoinPriceLED) that changes the colour on change of "the btc price".


### BTClock

![btlcock1](https://user-images.githubusercontent.com/63317640/236645582-44ff4a04-707d-4f34-ae3a-d854910bf44e.png)

[Djuri](https://github.com/dsbaars) has build an absolute incredible Clock that shows the blocktime.
And because he is a badass developer he even included a webUI to configure it and a link to an [STL file on Thingiverse](https://www.thingiverse.com/thing:6009628)..

![btclock2](https://user-images.githubusercontent.com/63317640/236645615-ce41f083-6908-44a7-9488-d3644e155cf7.jpg)

What you need
- 7x 2.13 b/w eInk screens (e.g. from https://aliexpress.com/item/1005004644515880.html or ebay) (the b/w/r don't have fast partial refresh)
- MCU (preferably an ESP32)
- 3D Printer
- Soldering Iron (to solder the header pins)
- Some dupont wires are handy, but if you chain them using the 2x8 pin headers you don't necessarily need them

![photo_2023-05-10_18-54-14](https://github.com/lnbits/lnbits/assets/63317640/f8c2222b-4680-40f1-94ee-3c8f9ab70a89)

Watch a [video of the BTClock in action](https://www.youtube.com/watch?v=rNEV0o21Tiw).

Djuris codebase and guide can be found [here](https://github.com/dsbaars/btclock_v2/wiki). Tick, Tock, next Clock 🕰️


### LoRa 

Lora and Mesh Networking also is a very interesting topic. Have a look at the following introductions, solutions, libraries and guides.

![lora1](https://user-images.githubusercontent.com/63317640/236645549-7b9fc8b5-c8ef-451f-bb76-c5d85a811ef7.jpg)

* [Video about btc and ham radio](https://www.youtube.com/watch?v=cFhHD64w2wM) - from 2019 but a very good introduction
* [Introduction to LoRa](https://youtube.com/watch?v=loHFSRbiaGM&feature=share) - Bandwith and Transmission
* [Range experiments](https://www.youtube.com/watch?v=yCLb2eItDyE) - Transmission up to 10km
* [Setting up meshtastic](https://www.youtube.com/watch?v=EAQI2ZSmxPU) - How to make it work
* [Reticulum](https://github.com/markqvist/Reticulum) - FOSS Hardware and Software Solution on esp
* [LoraCaster](https://github.com/valerio-vaccaro/LoraCaster) - Lora Caster github
* [APRS](http://www.aprs.org/) - Automatic Packet Reporting System
* [Article on mesh-nets](https://bitcoinmagazine.com/technical/making-bitcoin-unstoppable-part-one-mesh-nets) - BitcoinMagazine
* [Sharing PSBTs](https://github.com/brh28/btc-mesh) - BTC mesh
* [Holepunch](https://holepunch.to/) - Javascript Code as an app without servers
* [Arduino-Nostr library](https://github.com/lnbits/arduino-nostr) + [Meshtastic](https://meshtastic.org/)
* [Arduino-Nostr library](https://github.com/lnbits/arduino-nostr) + [espressif library](https://github.com/espressif/esp-mdf#esp-wifi-mesh-development-framework-%E4%B8%AD%E6%96%87)
* [Article on Mesh-Networks](https://arxiv.org/abs/2304.14559) - LNMesh: Who said you need internet to send bitcoin? 
* [Nostrmesh](https://github.com/lnbits/nostrmesh) - Ben started a Nostr+Meshtastic merge


<img width="235" alt="Bildschirm­foto 2023-05-06 um 00 23 38" src="https://user-images.githubusercontent.com/63317640/236578341-d3e6e0d1-08de-434e-8d61-0d042d8281cd.png">

There have been some pilot projects sending bitcoin via ham radio but no out-of-the-box solutions for lightning atm.
Come and build with us in the [Makerbits Telegram Group](https://t.me/makerbits).

***

## Resources


Guides

* [Instructions for LNpos, Candy Dispenser, Bitcoin Switch, ATM](https://ereignishorizont.xyz/) - in DE & EN 
* [Building with NFC](https://plebtag.com/links/) - Pos-Terminals, Beertaps and more


Code

* [Bitcoin Switch sketch that fires on LNURLw vouchers & NFC payments](https://codeberg.org/amiss.widen751/LNurlW-Switch) - Micropython version from [Hannes](https://t.me/btc_hans), flash to esp with [Thonny](https://www.youtube.com/watch?v=BzAo48cFhS8)
* [Bitcoin Switch sketch that fires two times with delay](https://twitter.com/KanutoTakumi/status/1656677405187252233) - Webinstaller version for [Kanuto](https://www.twitter.com/kanutotakumi/)
* [Beertap on a raspberry pi](https://codeberg.org/amiss.widen751/LN-Beertap_pi) - NFC capable from [Hannes](https://t.me/btc_hans), used for the Perfect Draft 
* [Beertap on a raspberry pi](https://github.com/satoshiradio/beertap/pulls) - NFC capable from [Satoshi Radio](https://t.me/SatoshiRadioROF)
* [Beertap on an esp32](https://codeberg.org/btchans/LN-Beertap) - no NFC, in Micropython from [Hannes](https://t.me/btc_hans)
* [Beertap on an esp32](https://github.com/pieterjm/BliksemBier/) - no NFC, Base Code for a Beertap from [Hero](https://t.me/Herovk)
* [Fork of Hero´s Code for the PlebTab](https://github.com/pieterjm/btap) - no NFC, [PlebTab](https://plebtap.de/) Beertap Code
* [Switch for a coffee machine](https://github.com/danielcharrua/Satoffee/tree/main/satoffee) - Satoffee and its [guide](https://danielpcostas.dev/satoffee-lightning-coffee/)


Libraries

* [Arduino Library for the esp32 & NFC Module PN532](https://github.com/bitcoin-ring/Adafruit-PN532-NTAG424) - esp32 NFC library for NTAG424 aka Boltcard (also used in the Bolty, pls see the chapter for the Bolty for hints on how to use it because it is otherwise hard to install) 
* [Arduino Library for the esp32 & NFC Module PN532](https://github.com/pieterjm/Adafruit-PN532-NTAG424) - by Hero
* [Arduino Library for the esp32 & NFC Module PN532](https://github.com/MichaelAntonFischer/NDEF) - by MichaelAntonFischer
* [Arduino Nostr library](https://github.com/lnbits/arduino-nostr) - interact with Nostr relays with an Arduino microcontroller, also see 👇🏼
* [Nostrmesh](https://github.com/lnbits/nostrmesh) - Ben started a Nostr+Meshtastic merge library for Nostr

_Concerning Nostr and LoRa also see LoRa section for a lib_


Bots

* [Nostr Bot](https://github.com/ponthief/nostr_boltcard_bot/) -  control your BoltCard with a Nostr Bot


Hardware

* [dev board with a built-in, high-resolution, IPS-color display](https://www.crowdsupply.com/morpheans/morphesp-240#products) - Morpheus esp32
* [Phenomeno QR-Code Printer](https://www.youtube.com/watch?v=RRSF0Ex5Oiw) - Print faucets, LNURLw or LNURLp, ..


PCB-Design

* [JLCPCB](https://jlcpcb.com/) - Order your own PCB
* [PCBWAY](https://pcbway.com/) - Order your own PCB
* [Microchip](https://microchip.com/) - Order your own PCB


Casing

* [Generate the template for Lasercuts](https://www.festi.info/boxes.py/) - Wooden Boxes 


Other Helpers
* [Cable connectors](https://www.amazon.co.uk/dp/B09XJZ8TRB?ref_=cm_sw_r_apan_dp_2EYEC6SRGTQGMRXA6GGF&th=1) - cheaper and easier than wago
* [Arduino](https://support.arduino.cc/hc/en-us/articles/360019833020-Download-and-install-Arduino-IDE) - Arduino, pretty basic must-have
* [PlatformIO](https://platformio.org/install) - PlatformIO, development platform for more advanced users (CLI based)
* [Visuino](https://www.visuino.eu/downloads/) - Visually programming Arduino
* [ESP32 Filesystem Uploader for Arduino](https://randomnerdtutorials.com/install-esp32-filesystem-uploader-arduino-ide/) - ESP32 contains a Serial Peripheral Interface Flash File System (SPIFFS)
* [Flashing an esp32 with esptool-js](https://espressif.github.io/esptool-js/) - very basic but working quite well
* [Visual Studio](https://code.visualstudio.com/Download) - Code editor (Windows)
* [Brackets](https://brackets.io/) - Code editor (FOSS, Win & Mac)
* [Setup a pi with one command](https://github.com/Calychas/ansible-pi) - Ansible Pi setup


Web-Page needed and no plan ?

* [FOSS WYSIWYG Web Builder](https://www.ambiera.com/rocketcake/de/download.html) - RocketCake
* [Hocoos Page-Builder](https://hocoos.com/) - AI WYSIWYG tool

Graphical QR Codes 
* [Nicer QR-Code](https://twitter.com/brandonstlucas/status/1670224050860195841) - generated with AI, payable with bicoin via LN

Bitcoin Sounds
* [Music and Vocals](https://www.myinstants.com/de/search/?name=Bitcoin) - originally build by Bencore for the [Memebox](https://github.com/lnbits/lnbits/wiki/Powered-by-LNbits#bitcoin-switch-%EF%B8%8F)

***

* [LNbits shop](https://shop.lnbits.com/) - DIY kits and readymade hardware gimmicks from the community
* [Collection of hardware projects using LNbits](https://github.com/lnbits/lnbits/wiki/Powered-by-LNbits#hardware-projects) - see what others did

* [Developing LNbits software & extensions](https://github.com/lnbits/lnbits/wiki/Developing-with-LNbits) - Contribute to LNbits development

***


# IF YOU ENCOUNTER TROUBLE DO NOT GIVE UP!

If you have checked this docu and your problem is not handled in the links given, come on over to the [MakerBits](https://t.me/makerbits) or the [german builders group](https://t.me/+hrYnqL4WT_Y1NGY6).

![photo_2023-04-08_14-25-23](https://user-images.githubusercontent.com/63317640/230720965-32db310e-c008-43d1-a80a-da91272d0088.jpg)


Ledger Live does not support the KuCoin network so your assets transferred via this network won’t be visible in Ledger Live. To access them you need to use a third-party wallet and Ledger device.

You can check your transaction ID provided by KuCoin Network [here](https://explorer.kcc.io/).  If you can see your transaction there, then it’s likely you didn’t use the right network for withdrawal.



**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)


## Before you start

* Make sure to **update Ledger Live** to the latest version.
* Make sure your Ledger device runs the latest OS (firmware) version. 
* Ensure that the latest version of the [<u>Ethereum (ETH) app</u>](https://support.ledger.com/article/360009576554-zd) is installed on your Ledger device.
* Once you’re all done, **close Ledger Live** as it can conflict with MetaMask.

## Connecting to a third-party wallet to access Ledger KCC address

### Installing MetaMask and adding the KCC network

1. Download and install the [<u>MetaMask extension</u>](https://metamask.io/download/) in your browser.
2. Plug your Ledger device into your computer and **open the Ethereum (ETH) app** on your device by navigating to the **Ethereum** icon and pressing both buttons simultaneously.
   Your Ledger device displays **Application is ready**.
3. Connect via the “hardware wallet” option by following [<u>these steps</u>](https://www.ledger.com/academy/security/the-safest-way-to-use-metamask).
4. Then, **click the network selector** located at the top of the MetaMask window.
    
5. Select **Add Network.**

<img height="950" width="668" alt="image" src="https://howtoledger.com/wp-content/uploads/2025/04/image-4.png" />

image

1. Click **Add a network manually.**

<img height="709" width="1024" alt="image" src="https://howtoledger.com/wp-content/uploads/2025/04/image-5-1024x709.png" />

image

1. Add the KuCoin **network** by using the **RPC data** below to connect:

```
Network Name: KCC-Mainnet 
New RPC URL: https://rpc-mainnet.kcc.network 
Chain ID: 321 
Currency Symbol: KCS 
Block Explorer URL: https://explorer.kcc.io/en
```

     8. Click **save**.

That’s it! You’ve successfully added the KuCoin network to MetaMask.

### Add your token as a custom token

Before adding your custom token, make sure you have the **contract address** of the token you want to add. For a full rundown of how to add a token, click [here](https://support.ledger.com/article/6375103346077-zd) to learn more.

#### Add token to MetaMask

1. Open the MetaMask extension in your web browser.
2. Select the **Assets** tab.
3. Scroll down and click **Import tokens.**



1. <img height="503" width="300" alt="images/14298859142941.png" src="https://ledgercustomersuccess.file.force.com/file-asset-public/asset_8171070953373C?oid=00D06000001SxsQ" />
2. Select the **Custom Token** tab.



1. <img height="503" width="300" alt="images/14298842609437.png" src="https://ledgercustomersuccess.file.force.com/file-asset-public/asset_8171070953373D?oid=00D06000001SxsQ" />
2. Insert the contract address of the token into the field **Token Contract Address.** 
3. The token symbol and token decimal will get filled automatically. You can edit it if needed.
4. Click **Add Custom Token.**
   You will see the token information and the balance (if you have these tokens at your address).
5. Click **Import Tokens.** 
   Congratulations, you added the custom token to MetaMask and it will become visible in the **Assets** tab in MetaMask.

## Send assets back to the exchange

Once you locate assets, you can send them back to KuCoin (using the KuCoin network) and then withdraw again with the right network.

You need to have some amount of native asset (KCS) of the KuCoin network in order to send tokens back to the exchange.

## Send your coins back to your Ledger account via the right network

1. **Sign in**, and go to the main dashboard on KuCoin[. ](https://www.kucoin.com/)
2. Select **Withdraw**.
3. Select **the coin** you’d like to withdraw.
4. Enter the **deposit address** you retrieved from Ledger Live.
5. Choose **the network** you’d like to send funds from. This is the important step, here. Be sure to not select the KCC network this time, but rather, ETH or whichever native network needs to be selected.
6. **Confirm** the selection.
# How to install Stakenet XSN Core wallet on macOS

## 1. Download XSN Core wallet and bootstrap
* On your web browser, go to `https://github.com/X9Developers/XSN/releases`
* In the section `Latest release`, download the latest macOS version of the XSN Core wallet. It's the one with `osx64` in its filename
* In the same section, download the latest bootstrap file

![01.png](https://raw.githubusercontent.com/hermesesus/XSN-tutorials/master/macOS/01.png)

* Once downloaded, you will find the files in the `Downloads` folder

![02.png](https://raw.githubusercontent.com/hermesesus/XSN-tutorials/master/macOS/02.png)

## 2. Place `bootstrap.dat` file inside `XSNCore` folder
### Open `Application Support` folder
* In `Finder`, select `Go` > `Go to Folder...`

![03.png](https://raw.githubusercontent.com/hermesesus/XSN-tutorials/master/macOS/03.png)

* Input `~/Library/Application Support/` then click on `Go`

![04.png](https://raw.githubusercontent.com/hermesesus/XSN-tutorials/master/macOS/04.png)

* In `Application Support`, create a new folder and rename it `XSNCore`

![05.png](https://raw.githubusercontent.com/hermesesus/XSN-tutorials/master/macOS/05.png)
![06.png](https://raw.githubusercontent.com/hermesesus/XSN-tutorials/master/macOS/06.png)
![07.png](https://raw.githubusercontent.com/hermesesus/XSN-tutorials/master/macOS/07.png)

* Open this newly created `XSNCore` folder
* Copy the `bootstrap.dat` file from `Downloads` then paste it in the `XSNCore` folder

![08.png](https://raw.githubusercontent.com/hermesesus/XSN-tutorials/master/macOS/08.png)
![09.png](https://raw.githubusercontent.com/hermesesus/XSN-tutorials/master/macOS/09.png)
![10.png](https://raw.githubusercontent.com/hermesesus/XSN-tutorials/master/macOS/10.png)

## 3. Launch XSN Core wallet
* In `Downloads` folder, open the downloaded archive of the XSN Core wallet to "unzip" it

![11.png](https://raw.githubusercontent.com/hermesesus/XSN-tutorials/master/macOS/11.png)

* In the newly "unzipped" folder, go to `bin`, then open `xsn-qt`

![12.png](https://raw.githubusercontent.com/hermesesus/XSN-tutorials/master/macOS/12.png)

* If you are asked to confirm the launch of the program, simply accept 

![13.png](https://raw.githubusercontent.com/hermesesus/XSN-tutorials/master/macOS/13.png)
![14.png](https://raw.githubusercontent.com/hermesesus/XSN-tutorials/master/macOS/14.png)

* The XSN Core wallet is now open!

> A terminal will be open alongside the wallet, that's normal.
>
> The synchronisation of the wallet will take a few hours, even with the bootstrap.

![15.png](https://raw.githubusercontent.com/hermesesus/XSN-tutorials/master/macOS/15.png)


> Note: if you need to back up your `wallet.dat` or edit `masternode.conf`, you will find these files inside the `XSNCore` folder (in `Application Support`)

![16.png](https://raw.githubusercontent.com/hermesesus/XSN-tutorials/master/macOS/16.png)


## How to enable `Coin Control` and `Masternode Tab`
* Click on `xsn-qt` > `Preferences...`
* In `Wallet` tab, tick the boxes in front of `Enable coin control features` and `Show Masternodes Tab`
* Click on `OK`
* Restart the wallet to activate the changes

![17.png](https://raw.githubusercontent.com/hermesesus/XSN-tutorials/master/macOS/17.png)
![18.png](https://raw.githubusercontent.com/hermesesus/XSN-tutorials/master/macOS/18.png)
You can add your game on _[[Studio Settings|STUDIO]]_ page:
* Go to _Studio Settings_ page (1)
* Click **+Game** (2)

![Add game](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/add_game_1.png)

* Enter "Game Title"
* Choose "Game Category"
* Choose "Game Art" 
* Press **Add Game**

![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/add_game_2.png)

Your game will be added to the game list.

![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/add_game_3.png)

Click your game in the game list and go to _Game Settings_ page.

On this page you can edit information about the game and get a game key from "Game Key" field.

![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/add_game_5.png)

Additionally you can enter the following  fields:

## iOS Settings

* **APN Certificate**

    > Create a _certificate request (SCR file)_ with **Keychain Access** application. Save it to disk.
![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/add_game_8.png)
![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/add_game_9.png)
![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/add_game_10.png)
 
    > Create an _App ID_ at the _iOS Developer Center_. 

    > Create a new _Apple Push Notification service SSL Certificate_ using the App ID and the certificate request. Download the certificate.

    > ![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/add_game_11.png)
![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/add_game_12.png)
![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/add_game_13.png)
![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/add_game_14.png)

    >Open a directory, where the certificate was saved. Convert this certificate to .pem file using a command line:

    ` openssl x509 -in certname.cer -inform DER -outform PEM -out certname.pem`

    > Choose _.pem_ file in "APN Certificate" field on _Game Settings_ page. 

* **APN Key**

* **APN Password**

    > Install the certificate (_.cer_) in **Keychain Access** application and select _Keys_ category. Click your iOS Push Certificate, than click **Export** in the menu. You will be prompted to create a password, you will need to enter the same password in _APN Password_ field on _Game Settings_ page. Save your _.p12_ file to the disk. 
![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/add_game_15.png)
![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/add_game_16.png)

    > Open a directory, where the file was saved. Convert this file to .pem file using a command line:

    `    openssl pkcs12 -in Certificates.p12 -out key.pem -nodes`

    > Choose this _.pem_ file in "APN Key" field on _Game Settings_ page. 

* **iOS Bundle Identifier**

    > Sign in to the _iOS Developer Center_. Click on the **Certificates, Identifiers and Profiles**. Choose **Identifiers** from _iOS Apps_ list. Click on the _App IDs_ tab, select your game and copy _iOS Bundle Identifier_. Paste it to "iOS Bundle Identifier" field on _Game Settings_ page.

    >![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/add_game_7.png)

## Android Settings
* **Android Public License Key**

    > Go to _Google Play Developer Concole_, select your game, copy YOUR LICENCE KEY FOR THIS APPLICATION (1) and paste it to "Android Public License Key" field.

* **Android Bundle Identifier**

    > Go to _Google Play Developer Concol_, select your game, copy information under the game title (2) and paste it to "Android  Bundle Identifier" field.

* **Android Game Id**

    > Go to _Google Play Developer Concol_, select your game, copy game id (3) and paste it to "Android Game Id" field.

    > ![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/add_game_6.png)

* **Android Notification Icon**
* **GCM Private Key**
    
    > Go to _Google API Console_. On the main page select _API Manager_. Click **Google Cloud Messaging** in _Mobile APIs_ section and enable API (press **Enable**). 
    > Go to the _Credentials_ section. Click **Create Credentials** and select _API key_. Select _Server key_ and press **Create**. API key is created. Copy it to _GCM Private Key_ field on _Game Settings_ page.

    >![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/add_game_17.png)
![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/add_game_18.png)
![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/add_game_19.png)
![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/add_game_20.png)
![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/add_game_21.png)


***
[[NEXT &rarr;|Dashboard]]
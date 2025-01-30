## What is DCNet?
DCNet is a cloud service dedicated to support select Dreamcast games with online features to be able to play them through Flycast seamlessly without the need of port-forwarding/UPNP configuration.

While connecting to Dreamcast Live servers through Flycast requires game-specific port-forward configurations in routers to be able to succesfully play in most if not all games, DCNet lets you play in any of the supported games from any functional internet connection without previous setup as it uses its own servers.

To use this feature, you just need to head to the Network tab, enable DCNet, and access the game's online mode as you normally would.

**This feature is currently only available in the latest Flycast dev build**, so you need to download that from the [Flycast builds website](https://flyinghead.github.io/flycast-builds/) and specifically download the build at the top of the **dev** list instead of the **master** list.

Note that for it to work, the ISP info stored in the emulated Dreamcast flash should be user "flycast1" or "flycast2" with password "password" (these are set by default by Flycast) - if you change these through a web browser, it won't work.

## Currently supported games:
* 4x4 Evolution
* ChuChu Rocket
* Dee Dee Planet
* Internet Game Pack
* Monaco Racing Simulation 2
* NBA 2K1
* NBA 2K2
* NCAA 2K2
* NFL 2K1
* NFL 2K2
* Ooga Booga
* PBA Bowling 2001
* Planet Ring
* POD: Speedzone
* StarLancer
* Toy Racer
* World Series Baseball 2K2
* Worms World Party

Additionally, the following games, while can also work without previous setup without the use of DCNet, are also compatible:
* F355 Challenge
* Phantasy Star Online v1 and v2
* Quake III
* Mobile Suit Gundam: Federation vs. Zeon [to be fully confirmed]

## Games in Alpha support

The following games are in Alpha/Test support, which means they are using very early code, so expect bugs and crashes at the moment.
* Ooga Booga
* NFL 2K2
* NFL 2K1
* NCAA 2K2
* NBA 2K2
* NBA 2K1
* World Series Baseball 2K2
* Internet Game Pack

## Guide to get started with DCnet. (W.I.P)

* Go to the **Settings** page on **Flycast** , and to the **Network** tab, and Check the box **DCnet** . (If you have issues also make sure you either turn ON or OFF **"ENABLE Unpn"** as depending on the router you have, this can help it or it can hurt. 

* * With **DCnet,** you can now connect via Cell Network, and open **WIFI,** and with the game play running at its native 33.6k modem speeds you will NOT chew up your mobile data plan if you have a data limit.

* * So, online play on Dreamcast at **33.6k** modem speeds mean that you use next to **no** data. With a little math we can take the data rate, **33.6 kbps**, make it easier to work with and we get **4.2 KB/s,** which over a time of **1,073,741,824 seconds** or **69.4 hours** will consume **1 GB** of data. 

*The actual time will most likely will be much longer due to protocol overhead, how the game works, connection instability typical of dial-up modems, and also the fact that most games are not sending data continually at the max speeds.) Even at these speeds, it is pretty amazing how the gameplay is so smooth.*

## Guides for individual games to get going. (W.I.P)


* **Pod Racer -** When you hit **"Network"** scroll 2 times to the left, till you are on **"ACCOUNT 1"** then once you dial in you MUST MAKE A NEW NAME, and then once that is done, you are able to use that name/pass combo to just login each time after, but this game you actually have to register the name you select, again, 6 digit name and pass please.

* **Quake III -** Go to **OPTIONS** from the **main menu > Player>** and set your name and player here, this is how you will be seen online. make sure you save and load this profile when you boot back in to the game to carry your data with you..

* **Toy Racer -** Will ask you for a Nickname to show you in games, and also asks for a password, for this game ANY password works. Type anything, even  a single letter, will breeze you thru.

* **Monaco Grand Prix -** Online requires you to hit **"NEW USER"** and register your nick and pass, use 6 chars minimum, then you can use this name after the initial creation to just "Connect" with every time after.

* **F255 Challenge -** Has no **REQUIRED** login info, BUT, go to **SETTINGS>GAME OPTIONS>** and set your name and country here. Then **SAVE** on the main menu to save this name profile. THEN on the Main menu go to **CAR PROFILE,** set any settings for the car, color, and number here (the name shown here is NOT what is seen online) and then SAVE right in this screen. Now normally, you will have to LOAD from the main menu AND load from this **CAR PROFILE** screen in order to have your name and car info for network play, so ensure you do this, OR just save a save state after you have loaded both, so when you play, you can load state, and that way you can join a game SUPER fast, rather then loading in both spots then trying to get logged on to play before the next race starts.

* **NBA 2K1, NBA 2k2, NFL 2K1, NFL 2k2, NCAA 2K2,  World Series Baseball 2K2, and Ogga Bogga -** The following games require you to "login" with a username and password combo, make sure each one is 6 characters long, and using the same name and pass combo is recommended to track your scoring. ***NOTE.** YOUR USERNAME AND PASSWORD MUST BE 6 CHARACTERS. ANY LESS WILL NOT BE ACCEPTED.*
  *Now in the 2k Games, as long as you use the same username login, it will start to track your scores!* 

* **ChuChu Rocket -** This game asks for a username and password, Verified as small as 3 characters for both, and use the same one to keep score tracking.

* **Dee Dee Planet -** The game servers to not check passwords anymore. So registration is not necessary and any user name/password is accepted

* **Planet ring -** This game requires a registration, but the unique part here (Verified with a 6 char password) is you need a **PRIVACY CODE.** I have verified it works by entering 10 letters in to the spot and continuing. I have NOT yet verified if 2 people can use the same random 10 digit code and be logged in at the same time.

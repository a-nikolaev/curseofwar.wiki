[![screenshot3](http://i.imgur.com/QhsgqRbs.png)](http://i.imgur.com/QhsgqRb.png)
[![screenshot2](http://i.imgur.com/JoVcPvTs.png)](http://i.imgur.com/JoVcPvT.png) 
[![gif-animation](http://i.imgur.com/K2AV6zSs.gif)](http://i.imgur.com/K2AV6zS.gif) 
![Curse of War logo](http://i.imgur.com/kKYIF2u.png)

[![screenshot-sdl1](http://i.imgur.com/i4CgNVes.png)](http://i.imgur.com/i4CgNVe.png) 
[![screenshot-sdl2](http://i.imgur.com/eUFmyjUs.png)](http://i.imgur.com/eUFmyjU.png) 
[![screenshot-sdl3](http://i.imgur.com/YM0nYQvs.png)](http://i.imgur.com/YM0nYQv.png)

**Curse of War** is a fast-paced action strategy game for Linux implemented using C and ncurses. SDL version is available since v1.2.

Unlike most RTS, you are not controlling units, but focus on high-level strategic planning: Building infrastructure, securing resources, and moving your armies.
The core game mechanics turns out to be quite close to WWI-WWII type of warfare, however, there is no explicit reference to any historical period.

**Multiplayer mode** is avaialble.

Packages for popular Linux distributions:
* Arch Linux: [[community](https://www.archlinux.org/packages/community/x86_64/curseofwar/)], [AUR git](https://aur.archlinux.org/packages/curseofwar-git/), and [AUR ncurses+SDL git](https://aur.archlinux.org/packages/curseofwar-with-sdl-git/).
* CRUX: [[contrib](http://crux.nu/portdb/?a=repo&q=contrib)].
* Debian: [[unstable](http://packages.debian.org/unstable/main/curseofwar)].
* Ubuntu: [PPA team](https://launchpad.net/~curseofwar), the game is in Ubuntu 13.10 [[universe]
(http://packages.ubuntu.com/saucy/curseofwar)]. 
* Android: [ZShaolin free light xda-dev](http://forum.xda-developers.com/showthread.php?t=2558481) and on the Google market

If you make a package for your distribution, please add it to this wiki, or send us a message.

**Where to get more information:**  
The official [Curse of War webpage](http://a-nikolaev.github.io/curseofwar/).  
Read full [README](https://github.com/a-nikolaev/curseofwar#readme).  
Also feel free to contact us or follow our news on Twitter: <https://twitter.com/curseofwar>.

## Videos
The most recent video by [gotbletu](http://www.youtube.com/user/gotbletu):

[![](http://i.imgur.com/mN7lBYi.png)](http://youtu.be/FZH4qbIxpx4) 

One recorded game session, and a short "How to play" video:

[![](http://i.imgur.com/4RSZixh.png)](http://youtu.be/EzGuR66gemw) 
[![](http://i.imgur.com/yxQPCUL.png)](http://youtu.be/Egh3Jw-XafU)

## Quick start
 A good and easy mode to start playing:

    $ curseofwar -i4 -q1 -dee

  Or, on a smaller map:

    $ curseofwar -i4 -q1 -dee -W16 -H16

Option `-i` sets inequality level, 4=high, 0=low. `-q1` gives you the best starting location, and `-dee` sets easy difficulty level of AI. To learn more about these and many other command line arguments, see help `$ curseofwar -h`

## Rules 

1. Cities (`W#W`, `i=i`, and ` n `) increase your country's population
2. Gold mines (`/$\`) give your gold, which is used to build new cities.
3. Put flags on the map to move your army. Press space to add and remove flags.
4. You play as the ruler of the green country.
5. Computer opponents have different personalities and different approach to control their armies
6. Game conditions can be adjusted with command line arguments, see `$ curseofwar -h`

## Controls

  `Arrow keys` and `H`, `J`, `K`, `L` are for moving the cursor

  `R` or `V`  to build village -> town -> castle

  `Space`    to add/remove a flag

  `X`        to remove all your flags

  `C`        to remove a half of your flags

## Multiplayer
To start a server for two players:
    
    $ curseofwar -E 2

To start a client and connect to the server:
    
    $ curseofwar -C <server's IP> 
  
To play with another person, you start a server, and both players start their clients, connecting to this server (i.e. if you run the server, you should connect to your own IP, `127.0.0.1`). See the last section of the [README](https://github.com/a-nikolaev/curseofwar#readme) file for details.

## Contacts

### Development:
* Mail:   curseofwar-dev@googlegroups.com
* Jabber: curseofwar-dev@conference.jabber.ru

### General:
* IRC:    #curseofwar on irc.freenode.net 
* News [on Twitter](https://twitter.com/curseofwar). 
## Goals

* To recreate late-2000s Roblox as exactly as possible, within legal limits.

    That includes:

  * Web-based character customization
    * Including the Tix currency
    * Including the free daily allowance (10)
    * Excluding the real-world money conversion
  * Web-based level browser
  * Web-based game launch
  * Installed game client
  * Installed game builder ("studio")
  * Third-person & first-person gameplay
  * Fully scriptable with Lua

* To improve upon the game
  * Allow play in-browser
  * Expand graphics capabilities in-game
  * Expand scripting system to encompass more options

# Architecture

## Client

Client experimentally comes in two forms:

### Java

Java engine using either OGRE renderer (to be faithful to the original Roblox) or libGDX (for ease of use).

Launched via Java Web Start, to make updating the game seamless.

GDX provides networking, else manually implement Netty or GDX.net

### C#

Godot engine provides rendering & networking.

### (fallback) C++

Custom engine provides OGRE rendering, EnTT provides entity management.

Fallback of last resort.

## Server

Server is an unknown.

Must be able to support maximal players (maximal "world instances" running side by side, unable to affect each other) at one time with minimal system resource usage.






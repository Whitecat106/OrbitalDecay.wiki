## Introduction

This plugin is intended to simulate Orbital Decay based on various real life equations and perturbations; for a Stock or Real Solar System Kerbal Space Program Install. 

***

## How to Install 

Simply download the latest version from the SpaceDock:  [Here](http://www.spacedock.info/mod/437/Orbital%20Decay) 

Install the contents of the Orbital Decay x.x.x/GameData folder into your KSP GameData directory. 

Keep up to date with development changes and bug alerts by checking the release forum: [Here](http://forum.kerbalspaceprogram.com/index.php?/topic/116818-112-orbital-decay-v142-13052016-lots-of-fixes/&page=9#comment-2579672) 
***

## Using the Mod

***

###How it works

This mod models the four main types of orbital decay / orbital perturbation, whilst leaving room for N-Body simulation modifications. The four modeled types are: 

### Atmospheric Drag

Atmospheric Drag is the greatest of the four effects, it occurs on vessels which orbit an atmospheric planet, such as Kerbin/Earth or Eve/Venus. Atmospheric Drag effects only the Semi Major Axis and Eccentricity, and therefore altitude and speed, of an orbiting vessel. The drag is greatest at low altitude orbits around planets with a dense atmosphere. This form of drag is also dependent on the Mass and Area of a vessel, and also the conditions of the solar system over a 9-13 year cycle, such as Solar Radio Flux (F10.7) and the Geomagnetic Index(Ap) (Both of which are modeled by the SCS plugin included in this mod).

The following equations define atmospheric drag on a satellite of Mass **m** (Kg), Area **a**, Orbiting Body **b** at altitude **h** (Km), with solar flux (**F10.7**) and geomagnetic index (**Ap**):


Where; 

* **T** = Exotheric Temperature of the Body atmosphere
* **M** = Molecular atmospheric mass 
* **H** = Arbitrary Scale Height
* **ρ** = Atmospheric Density

* **T** = 900 + 2.5 ( **F10.7** - 70 ) + 1.5**Ap**
* **M** = 27 - 0.012 ( **h** - 200 )
* **H** = **T** / **M**



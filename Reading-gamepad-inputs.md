# Overview
Reading capabilities are provided by the [`rController`](https://github.com/PCplays/gamePyd/blob/c50288173c49580befec0b7c80fb7f8301b32ff7/gamepyd/readPad.py#L55) class in in [readPad.py](https://github.com/PCplays/gamePyd/blob/master/gamepyd/readPad.py). It's initialization is as simple as choosing port number of the gamepad you want to observe. By default, it'll read controller 1
```
player1Controller=rController() #Supported ports are 1,2,3,4
```
## Basic capability
The [`read`](https://github.com/PCplays/gamePyd/blob/c50288173c49580befec0b7c80fb7f8301b32ff7/gamepyd/readPad.py#L84) property provides a simple way to read the instantaneous state of the corresponding gamepad as a dictionary. The dictionary's key's refer to different inputs on the controller. The values buttons and D-pad are stored as Boolean. Each analog stick has one value for its x-axis, and one for y-axis, both being between `32767` and `-32767`. The triggers' values are stored as an unsigned 8-bit integer, i.e. lie between `0` and `255`.
As an example, invoking
```
player1Controller.read
```
shall have a result like:
```
{'LT': 255, 'RT': 0, 'Lx': 11654, 'Ly': 32767, 'Rx': 1813, 'Ry': 1406, 'UP': False, 'DOWN': False, 'LEFT': False, 'RIGHT': False, 'START': False, SELECT': False, 'L3': False, 'R3': False, 'LB': False, 'RB': False, 'A': False, 'B': False, 'X': False, 'Y': False}
```

## Convenience methods
As one generally wants to capture a sequence of inputs, we have the [`prettyRead`](https://github.com/PCplays/gamePyd/blob/c50288173c49580befec0b7c80fb7f8301b32ff7/gamepyd/readPad.py#L100) function for this very purpose. Its arguments are: `duration` to record for in seconds, `rate` at which to poll per second and optionally, a filename, `file` to save dataframe into(if the file already exists, it'll be **overwritten**). Finally, it returns a dataframe with gamepad-state dictionaries as rows, with the addition of: time in nanoseconds, time difference between consequent reads in milliseconds and error from the requested rate.
```
player1Controller.prettyRead(duration=5, rate=float(1 / 120), file="",type="df",) #These are the default values
```
Note that once invoked, there's no pause before the capture starts, so you'll ideally want to switch to the game immediately.
Also, the type is there as a placeholder for now, the intention is to add support for saving and/or returning different formats. Namely pytorch and tensorflow types.  
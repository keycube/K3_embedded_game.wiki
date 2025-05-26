This page aims to keep a log of every major problem we encountered during this project, in the case that we get the problem again and don't remember the fix. This page may also be helpful for anyone working with hardware and/or software similar to ours.
All the fixes listed have been tested on a Raspberry Pi PICO 2 W, with CircuitPython V10.0.0 installed, unless mentioned otherwise.

## PICO is hardly detected by the explorer, and is stuck in read-only

CIRCUITPY Drive does not show in the file explorer, unless waiting for a few minutes, after which it is stuck in read-only mode. Reflashing the ***.uf2*** does not reset the content of the PICO and so the issue persists.

The solution can be found [here](https://learn.adafruit.com/welcome-to-circuitpython/troubleshooting#circuitpy-drive-issues-2978456).
In short, entering safe mode (explained in the solution below), deleting any library, emptying the code.py file and replugging the PICO should fix the problem.

<details>
  <summary>Copy-pasted solution from learn.adafruit.com</summary>

# CIRCUITPY Drive Issues

You may find that you can no longer save files to your **CIRCUITPY** drive. You may find that your **CIRCUITPY** stops showing up in your file explorer, or shows up as **NO_NAME**. These are indicators that your filesystem has issues. When the **CIRCUITPY** disk is not safely ejected before being reset by the button or being disconnected from USB, it may corrupt the flash drive. It can happen on Windows, Mac or Linux, though it is more common on Windows.

Be aware, if you have used Arduino to program your board, CircuitPython is no longer able to provide the USB services. You will need to reload CircuitPython to resolve this situation.

The easiest first step is to reload CircuitPython. Double-tap reset on the board so you get a **_boardname_BOOT** drive rather than a **CIRCUITPY** drive, and copy the latest version of CircuitPython (**.uf2**) back to the board. This may restore **CIRCUITPY** functionality.

If reloading CircuitPython does not resolve your issue, the next step is to try putting the board into safe mode.

### Safe Mode

Whether you've run into a situation where you can no longer edit your **code.py** on your **CIRCUITPY** drive, your board has gotten into a state where **CIRCUITPY** is read-only, or you have turned off the **CIRCUITPY** drive altogether, safe mode can help.

**Safe mode** in CircuitPython does not run any user code on startup, and disables auto-reload. This means a few things. First, safe mode _bypasses any code in_ **boot.py** (where you can set **CIRCUITPY** read-only or turn it off completely). Second, _it does not run the code in_ **code.py**. And finally, _it does not automatically soft-reload when data is written to the_ **CIRCUITPY** _drive_.

Therefore, whatever you may have done to put your board in a non-interactive state, safe mode gives you the opportunity to correct it without losing all of the data on the **CIRCUITPY** drive.

### Entering Safe Mode in CircuitPython 7.x and Later

You can enter safe by pressing reset during the right time when the board boots. Immediately after the board starts up or resets, it waits one second. On some boards, the onboard status LED will blink yellow during that time. If you press reset during that one second period, the board will start up in safe mode. It can be difficult to react to the yellow LED, so you may want to think of it simply as a "slow" double click of the reset button. (Remember, a fast double click of reset enters the bootloader.)

### Entering Safe Mode in CircuitPython 6.x

You can enter safe by pressing reset during the right time when the board boots.. Immediately after the board starts up or resets, it waits 0.7 seconds. On some boards, the onboard status LED (highlighted in green above) will turn solid yellow during this time. If you press reset during that 0.7 seconds, the board will start up in safe mode. It can be difficult to react to the yellow LED, so you may want to think of it simply as a slow double click of the reset button. (Remember, a fast double click of reset enters the bootloader.)

### In Safe Mode

Once you've entered safe mode successfully in CircuitPython 6.x, the LED will pulse yellow.

If you successfully enter safe mode on CircuitPython 7.x, the LED will intermittently blink yellow three times.

If you connect to the serial console, you'll find the following message.

```
Auto-reload is off.
Running in safe mode! Not running saved code.

CircuitPython is in safe mode because you pressed the reset button during boot. Press again to exit safe mode.
```

Press any key to enter the REPL. Use CTRL-D to reload.

You can now edit the contents of the **CIRCUITPY** drive. Remember, _your code will not run until you press the reset button, or unplug and plug in your board, to get out of safe mode._

At this point, you'll want to remove any user code in **code.py** and, if present, the **boot.py** file from **CIRCUITPY**. Once removed, tap the reset button, or unplug and plug in your board, to restart CircuitPython. This will restart the board and may resolve your drive issues. If resolved, you can begin coding again as usual.

If safe mode does not resolve your issue, the board must be completely erased and CircuitPython must be reloaded onto the board.
</details>

## Testing keyboard functionality without having the fully operational Keycube

One major issue we encountered pretty quickly was that we didn't have the final Keycube from the start. During the first two weeks, we had to simulate input using the computer's actual keyboard. We found a way to do this by doing inputs directly in the PICO's console, and having the CircuitPython code read stdin's contents character by character. This somewhat worked and allowed us to make a simple program where a square would be displayed on the PICO's screen and could be moved using the WASD keys of the computer.

However, this meant that instead of directly using key presses, the code was using inputs that were typed in, causing two issues:
- When holding a key, there is a waiting time between the first character and the others
- Only one key can be pressed at a time, since any other key won't be typed

In order to fix this problem, we came up with a temporary fix using the AutoHotKey script language, which allows easy input manipulation. The idea was to make a script that would force-type every 1/60th of a second the characters corresponding to the keys that were currently pressed. The characters would be separated by a `|` to signify the end of the frame. So for instance, if the player were to hold the W, S, and E keys for exactly 3 frames, the output would be changed to `wse|wse|wse|`, which could then be interpreted by the CircuitPython code. We managed to make a script that almost worked, save for a bug that made it so sometimes keys being released wouldn't be registered.

<details>
<summary>Almost functional AutoHotKey script</summary>

```ahk
#Requires AutoHotkey v2.0

SetKeyDelay(0, 0)

ActualKeyNames := Map()
ActualKeyNames[16] := 'a'
ActualKeyNames[17] := 'z'
ActualKeyNames[18] := 'e'
ActualKeyNames[19] := 'r'
ActualKeyNames[20] := 't'
ActualKeyNames[21] := 'y'
ActualKeyNames[22] := 'u'
ActualKeyNames[23] := 'i'
ActualKeyNames[24] := 'o'
ActualKeyNames[25] := 'p'

ActualKeyNames[30] := 'q'
ActualKeyNames[31] := 's'
ActualKeyNames[32] := 'd'
ActualKeyNames[33] := 'f'
ActualKeyNames[34] := 'g'
ActualKeyNames[35] := 'h'
ActualKeyNames[36] := 'j'
ActualKeyNames[37] := 'k'
ActualKeyNames[38] := 'l'
ActualKeyNames[39] := 'm'

ActualKeyNames[44] := 'w'
ActualKeyNames[45] := 'x'
ActualKeyNames[46] := 'c'
ActualKeyNames[47] := 'v'
ActualKeyNames[48] := 'b'
ActualKeyNames[49] := 'n'



KeysHeld := Map()

hook := InputHook()
hook.KeyOpt("{All}", "N")
hook.OnKeyDown := addKey
hook.OnKeyUp := removeKey
hook.Start()

addKey(hook, vk, sc)
{
    if (!KeysHeld.Has(sc))
        KeysHeld[sc] := vk
}

removeKey(hook, vk, sc)
{
    if (KeysHeld.Has(sc))
        KeysHeld.Delete(sc)
}

while (true)
{
    send_inputs := false
    string_output := ""
    for (key in KeysHeld)
    {
        if (ActualKeyNames.Has(key))
        {
            send_inputs := true
            string_output := string_output ActualKeyNames[key]
        }
    }
    string_output := string_output "|"

    if (send_inputs)
    {
        Send(string_output)
    }

    Sleep(16)
}
```
</details>

However, since then, we've been provided a working temporary Keycube, meaning that the above fix attempt became obsolete. The issue became different: instead of having to get inputs from our keyboard's computer, we had to transfer the input info from the Keycube to our PICO, as the two have yet to be connected together. We were able to do that by writing and running a Python script on a computer in which both devices are plugged in; the script in question takes the Keycube's console output and pastes it to the PICO's console input, which can then be interpreted in the PICO's CircuitPython code.

<details>
<summary>"Input info transfer" Python script</summary>

```python
import serial

keycube_port = 'COM5' # Keycube device port, will change depending on computer
pico_port = 'COM4'    # Pico device port, will change depending on computer

baudrate = 115200

keycube_ser = serial.Serial(keycube_port, baudrate, timeout=1)
pico_ser = serial.Serial(pico_port, baudrate, timeout=1)


while True:
    line = keycube_ser.readline().decode('utf-8', errors='ignore').strip()
    if line:
        #print(line)
        pico_ser.write((line + "\r\n").encode("utf-8"))
```
</details>

More details on the solution can be found in this [[wiki section|How to setup Raspberry Pi PICO 2 with CircuitPython and screen#Receive Input from the K3 to the Pico Through a Computer]].
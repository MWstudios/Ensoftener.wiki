There are four pillars of what makes a game: Graphics, sound, input and logic. Starting with Ensoftener 2.0 and 3.0, the library isn't just about graphics, it's about sound and input as well. And since all three are solved, you may now focus only on game logic. Input and sound can be found under the `Ensoftener.Input` and `Ensoftener.Sound` namespaces, respectively.
# Input
To get some info about your mouse cursor, simply use `Input.MouseX`, `Input.MouseY` and `Input.[ButtonName].Held`.

To get keyboard input, use `Input.IsKeyPressed()` or `Input.IsKeyEnabled()`. You might not know this, but Caps Lock, Num Lock and Scroll Lock aren't the only keys that have an on/off state. In fact, every key on the keyboard has an on/off state.

If you have an Xbox controller (like me), you can try getting inputs via `XboxInput.Controller[n].IsButtonPressed()`, as well as their joystick locations. You can also vibrate a controller via `XboxInput.Controller[n].Vibrate()`.
# Sound
Ensoftener uses `WindowsMediaPlayer` to play sounds. It's usually tedious to set up and only works half of the time, but once it's set up, it works well. In this case, it is already set up. For example, here's how you make a looping MP3:
```csharp
using Ensoftener.Sound;

WMPSound sfx = new WMPSound("sound.mp3");
sfx.Loop = true;
sfx.Volume = 100;
sfx.Play();
```
Currently, only `WMPSound.Balance` does nothing, but that's the only issue I've met. Other than that, it works flawlessly.
# How does it work?
Each feature described here was set up in a different way:
* Mouse input is recieved via `Global.Form.MouseMove` and `Global.Form.MouseWheel` events. You can also set the mouse position, which is done via `Cursor.Position`. But before the mouse position is set, the coordinates need to be converted to screen coordinates.
* Keyboard input is recieved via `GetKeyboardState` from user32.dll. I'm aware that there's a hundred other ways to do it, but this was, is and always will be the fastest way.
* All controller inputs are done via `XInputGetState` and `XInputSetState` from xinput9_1_0.dll. This library was introduced with Windows Vista, so compatibility is not a problem.
* WMPSound is a simpler variation of the `WindowsMediaPlayer` class from wmp.dll. All the methods and properties were already there, but you had to know where they are, because they were quite hidden in the sea of settings and subclasses.

Now you may argue that you can set this up yourself. Of course you can set this up yourself, just like everything else in here. But the point of Ensoftener is to simplify everything, to make it more achievable. And all the stuff that was done for SharpDX was really calling for this, because anyone could get easily lost.
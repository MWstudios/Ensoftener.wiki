# Installing
If you want to add Ensoftener to your project, you need .NET 5.0 and the following packages:
* SharpDX
* SharpDX.Desktop (ignore any errors)
* SharpDX.Direct2D1
* SharpDX.Mathematics

Then, download the library from the release tab and add it as a project reference in your solution. (There is a second library called EnsoftenerCpp.dll, but as of Ensoftener 3.1, it does nothing useful.)

Now it should be up and working!
# Getting it to work
If you don't have experience with SharpDX, it doesn't matter, you can later play with the drawing commands after we're done with setting this up.
First, create a new Windows Forms (.NET Core) project. Select .NET 5.0 or later, which is what Ensoftener runs on.

Throw out Form1.cs, Form1.Designer.cs and Form1.resx, because we will be creating a custom window and we don't need the default one to exist. Delete everything inside the `Main()` method and create a new method below, which will be used for rendering. Your Program.cs will now look like this:
```csharp
using SharpDX.Windows;
using Ensoftener;

namespace Ensoftener_test
{
	static class Program
	{
		[MTAThread] //multithreaded rendering
		static void Main()
		{
		}

		static void Render()
		{
		}
	}
}
```
In `Main()`, paste the following:
```csharp
static void Main()
{
	Global.Form = new("Window Title") { ClientSize = new(1600, 900) };
	Global.Initialize(1); // 1 setup for now
	RenderLoop.Run(Global.Form, Render); //the second parameter is the Render method we created earlier. You need the SharpDX.Windows namespace for this
}
```
Now let's setup the `Render()` method. The `Global` class stores a list of setups, however so far we've created only one. The "DC" is what's responsible for all rendering. We'll use it to turn the screen red.
```csharp
static void Render()
{
	Global.BeginRender();
	Global.Setups[0].DC.BeginDraw();

	Global.Setups[0].DC.Clear(new RawColor4(1, 0, 0, 1));

	Global.Setups[0].DC.EndDraw();
	Global.EndRender(); 
}
```
If you run the project, you should be seeing a red window.
# How does it work?
The first components that are created by Ensoftener are a `D3DDevice` and a `DirectWrite` factory used for rendering text. These are created using the new() command and don't need anything to be made. Then, a `D2DFactory` and a `D2DDevice` is created based on the first two. Independently on those, there's a `DXGIFactory` and a `SwapChain` that displays the final output on the screen.

Then, the library fabricates a specified amount of "setups", which is a group of components that have its own render target to draw. The MSDN says that every render target needs its own device for multithreaded rendering to work, however if it really works, I'm not sure. Each setup has a `Bitmap` that serves as the target and a `DeviceContext` for the actual drawing. My full implementation can be found in Global.cs.
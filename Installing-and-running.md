# Installing
If you want to add Ensoftener to your project, you need .NET 5.0 and the following packages:
* SharpDX
* SharpDX.Desktop (ignore any errors)
* SharpDX.Direct2D1
* SharpDX.Mathematics

Then, download the library from the release tab and add it as a project reference in your solution. There is a second library called EnsoftenerCpp.dll, but you won't need it unless you're using compute shaders, which is not an issue now.

Now it should be up and working!
# Getting it to work
This tutorial assumes that you already have some experience with Windows Forms. If you don't have experience with SharpDX, it doesn't matter, you can later play with the drawing commands after we're done with setting this up.

In Form1.cs (or your form file), create a new `Form` class that you'll be running from Program.cs. The class will have a constructor, a `Run()` method and a method for rendering.
```csharp
public partial class Form1 : Form
{
	public Form1()
	{
	}
	public void Run()
	{
	}
	private void Render()
	{
	}
}
```
In Program.cs, change the `Main()` method to this:
```csharp
[MTAThread] //multithreaded application
static void Main()
{
	Application.SetHighDpiMode(HighDpiMode.SystemAware);
	Application.EnableVisualStyles();
	Application.SetCompatibleTextRenderingDefault(false); // default WinForms methods
	
	var game = new Form1(); game.Run(); // run the form class
}
```
In Form1's constructor, paste the following:
```csharp
public Form1()
{
	// We're making a form in a form. The form we're making will not show up, instead, Global.Form will.
	Global.Form = new("Window Title") { ClientSize = new(1600, 900) };
	Global.Initialize(1); // 1 setup for now
	InitializeComponent(); // Default WinForms constructor. This one's necessary even when you're not working with DirectX
}
```
In the `Run()` method, reference `Global.Form` and your render method:
```csharp
using SharpDX.Windows;

public void Run()
{
	RenderLoop.Run(Global.Form, Render);
}
```
Now let's setup the `Render()` method. The `Global` class stores a list of setups, however so far we've created only one. The "DC" is what's responsible for all rendering. We'll use it to turn the screen red.
```csharp
private void Render()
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
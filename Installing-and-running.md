## Installing
If you want to add Ensoftener to your project, you need .NET 5.0 and the following packages:
* SharpDX
* SharpDX.Desktop (ignore any errors)
* SharpDX.Direct2D1
* SharpDX.Mathematics

Then, download the library from the release tab and add it as a project reference in your solution.
Now it should be up and working!
## Getting it to work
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
	Global.Form = new("Window Title") { ClientSize = new(1600, 900) };
	Global.Initialize(1); // 1 device context for now
	InitializeComponent(); // default WinForms constructor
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
Now let's setup the `Render()` method. The `Global` class stores a list of device contexts, however so far we've created only one.
```csharp
private void Render()
{
    Global.BeginRender();
	Global.DCs[0].BeginDraw();
	Global.DCs[0].Clear(new RawColor4(1, 0, 0, 1));
	Global.DCs[0].EndDraw();
    Global.EndRender(); 
}
```
If you run the project, you should be seeing a red window.
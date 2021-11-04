# How to do it
So far, we've only referenced `Global.Setups[0].DC`, which means we could only draw to one bitmap at a time. However, you can specify more than just one setup for drawing. In the constructor, set `Global.Initialize()` to 2 or more. You may now draw on multiple device contexts, but you can still display only one. Which one, is decided by `Global.OutputSetup`.
```csharp
static void Main()
{
	Global.Form = new("Window Title") { ClientSize = new(1600, 900) };
	Global.Initialize(2); //two render targets
	Global.OutputSetup = Global.Setups[1]; //this is the one that'll show up on the window
	//Resizes the setup when the window resizes. Global.Setups[1] has it already set to true because it's the OutputSetup now.
	Global.Setups[0].ResizeWithScreen = true;
}
static void Render()
{
	Global.BeginRender();
	
	Global.Setups[0].DC.BeginDraw();
	Global.Setups[0].DC.Clear(new RawColor4(1, 0, 0, 1)); //red
	Global.Setups[0].DC.EndDraw();
	
	Global.Setups[1].DC.BeginDraw();
	Global.Setups[1].DC.Clear(new RawColor4(0, 1, 0, 1)); //green
	Global.Setups[1].DC.EndDraw();
	
	Global.EndRender(); //Global.Setups[1].DC shows up on the window
}
```
Now, the screen should show up as green instead of red. But if you load a bitmap from the first context and draw it onto the second, it'll turn red again. It doesn't matter what context you use while creating an effect, a bitmap or an SVG. Any resource can be used in any context.
# How does it work?
See "Installing and running" for details on how the library creates multiple render targets.

When `Global.EndRender()` is called, the rendering is done and the setup that was set as the `OutputSetup` draws itself on `Global.FinalDC`, which in return passes itself to a `SwapChain` that then presents itself on screen. If you delete a setup that used to be the output, the library locks on to the last device context, sets it as the output and sets `ResizeWithScreen` to true.
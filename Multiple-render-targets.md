# How to do it
So far, we've only referenced Global.DCs[0], which means we could only draw to one bitmap at a time. However, you can specify more than just one setup for drawing. In the constructor, set Global.Initialize() to 2 or more. You may now draw on multiple device contexts, but you can still display only one. Which one, is decided by Global.OutputDevice.
```csharp
public Form1()
{
	Global.Form = new("Window Title") { ClientSize = new(1600, 900) };
	Global.Initialize(2); //two render targets
	Global.OutputDevice = 1; //this is the one that'll show up on the window
	Global.DCs[1].ResizeWithScreen(true); //it's the window output now, which means it has to resize
}
private void Render()
{
    Global.BeginRender();
	
	Global.DCs[0].BeginDraw();
	Global.DCs[0].Clear(new RawColor4(1, 0, 0, 1)); //red
	Global.DCs[0].EndDraw();
	
	Global.DCs[1].BeginDraw();
	Global.DCs[1].Clear(new RawColor4(0, 1, 0, 1)); //green
	Global.DCs[1].EndDraw();
	
    Global.EndRender(); //Global.DCs[1] shows up on the window
}
```
Now, the screen should show up as green instead of red. But if you load a bitmap from the first context and draw it onto the second, it'll turn red again. It doesn't matter what context you use while creating an effect, a bitmap or an SVG. Any resource can be used in any context.
# How does it work?
See "Installing and running" for details on how the library creates multiple render targets.

When `Global.EndRender()` is called, the rendering is done and the `SwapChain` that was set as the `OutputDevice` presents its contents to the screen. If you delete a setup that used to be the output, the library locks on to the nearest device context and sets it as the output. However, the `ResizeWithScreen()` method would still have to be called manually.
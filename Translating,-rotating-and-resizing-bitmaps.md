# How to do it
If you've tried bitmap rendering in the previous tutorial, you've probably noticed that the bitmap had been rendered at a specified coordinate. But what if we wanted to scale or rotate it? For that case I've prepared another class, `EffectTransformer`, which is essentialy simplified `AffineTransform2D`.
Create a new `EffectTransformer` object in the constructor and turn the `bmp` from earlier into a global variable (because disposing and loading on every frame would ruin the transformer).
```csharp
private EffectTransformer tt1;
private Bitmap bmp;

public Form1()
{
	//... previous code from earlier
	
	bmp = Global.DCs[0].LoadBitmapFromFile("your bitmap.png");
	tt1 = new EffectTransformer(Global.DCs[0], testShader);
	tt1.X = 100; //position
	tt1.Y = 100;
	tt1.ScaleX = 2; //width multiplier
	tt1.Angle = 90; //rotation in radians
}
```
Now, we'll get rid of the previous code where we loaded a bitmap on the fly and rendered a shader on it. Instead, we'll render the newly created transformer.
```csharp
private void Render()
{
	Global.BeginRender();
	Global.DCs[0].BeginDraw();
	
	Global.DCs[0].Clear(new RawColor4(255, 0, 0, 255));
	Global.DCs[0].DrawEffectTransform(tt1);
	
	Global.DCs[0].EndDraw();
	Global.EndRender(); 
}
```
# How does it work?
As I've said, `EffectTransformer` is an `AffineTransform2D` effect in disguise. `AffineTransform2D` has a `TransformMatrix` which is manipulated via `Matrix3x2.Transformation()`, and that's where the scale and rotation goes. You could skew a bitmap with this, but that's a feature yet to be added.

Of course adding another effect in your render method decreases performance, and that's why you don't need an `EffectTransformer` if you just want the bitmap to move without scaling or rotating. You may use `DeviceContext.ChainDrawBitmap()` and specify the position there.
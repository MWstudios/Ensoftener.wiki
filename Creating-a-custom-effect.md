# How to do it
SharpDX's `CustomEffectBase` class is by itself useless, however I've set up a much better class, `ShadedEffectBase`, which allows you to create a new shader within several lines. This tutorial assumes you already have a CSO shader file prepared, because covering the shading side and HLSL creation would be a long story. To summarize, you would download HLSL tools for Visual Studio and create a C++ project where you would write the HLSL files.

This is a basic HLSL file that shows a red and green color based on coordinates.
```hlsl
Texture2D InputTexture : register(t0);
SamplerState InputSampler : register(s0);

float4 main(float4 pos : SV_POSITION, float4 posScene : SCENE_POSITION, float4 uv0 : TEXCOORD0) : SV_Target
{
	return float4(uv0.xy, 0, 1); //R and G, B, A
}
```
First, you create a class that represents the shader. Copy-paste this class everytime you want to add a new one.
```csharp
public class Shader1 : ShadedEffectBase
{
	static Guid sGuid = Guid.NewGuid();
	
	public Shader1() : base(sGuid) { }
	
	public static void Register(SharpDX.Direct2D1.Factory2 d2f, string csoShaderFile)
	{
		SetShaderFile(csoShaderFile); d2f.RegisterEffect<Shader1>(); // set this to your classname
	}
}
```
In your Form, create an `Effect` object and add this to the constructor:
```csharp
private Effect testShader;

public Form1()
{
	Shader1.Register(Global.D2DFactory, "your shader.cso");
	testShader = new Effect<Shader1>(Global.DCs[0]);
}
```
Let's test the shader out. You can wither apply it to the whole screen...
```csharp
Global.DCs[0].RenderScreenShader(testShader);
```
...or you can load a bitmap and then apply the shader on that. In that case the shader only covers the bitmap, the rest of the screen remains untouched.
Feel free to render the bitmap itself without the shader, just to assure it shows up.
```csharp
var bmp = Global.DCs[0].LoadBitmapFromFile("your bitmap.png");
testShader.SetInput(0, bmp, true);
Global.DCs[0].DrawImage(testShader, new RawVector2(100, 100)); //bitmap position
bmp.Dispose();
```
# How does it work?
Each custom effect needs to implement several methods in order to work. When created, the effect loads a pixel shader and sets the buffer precision, in this case a 32-bit floating point. The only way to change the shader path on the fly is to make the variable static and expose it via a method, which is exactly what I did via `ShadedEffectBase.Register()`.

Then, the effect specifies the rectangle size to draw on. By default, it's the same size as the size of the texture inputs, but I've made a workaround where you can change it (more on that in "Adding a constant buffer and changing border size"). Then, before rendering, the effect sets up its constant buffer and uses the `SetSingleTransformNode()` shortcut to quickly create a shader nodegraph (more on that in "Using 32-bit float color depth").

It'd be probably worth noting that an effect has a title, author and a description field, but these are absolutely useless and cannot be accessed in any way. I'm not sure what role does it play in Direct2D, most likely an unfinished feature that was supposed to show up in some node editor. But so far, Microsoft has only made a shader node editor for Direct3D, which is currently beyond our scope. If you're interested, you can enable the Direct3D node editor in Visual Studio Installer's components.
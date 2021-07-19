A shader can have a constant buffer, that is, a struct with parameters that are passed to the GPU each frame. Since we can't access the shader class directly, we can only set parameters via `Effect.SetValue()` (blame Microsoft for this decision, not the SharpDX devs).
## Important notice
The values are passed to the GPU in chunks of 4 bytes. If you're passing a short or a boolean, you're gonna need to set the struct's layout to LayoutKind.Explicit and then manually adjust the values' offsets to multiples of 4, or they will all turn into garbage!
# How to do it
First, we add a struct and several properties to our shader class that will serve as the constant buffer:
```csharp
public struct Shader1Parameters
{
	public float param1, param2;
}

public class Shader1 : ShadedEffectBase
{
	public Shader1Parameters cBuffer;
	
	[PropertyBinding(0, "0", "0", "0")] //This attribute is required for Direct2D to access the constant buffer.
	public float Param1 { get { return cBuffer.param1; } set { cBuffer.param1 = value; } }
	
	[PropertyBinding(1, "0", "0", "0")] //The first number is the property's index, the rest isn't important. Remember to assign it a unique index!
	public float Param2 { get { return cBuffer.param2; } set { cBuffer.param2 = value; } }
	
	### # public override void UpdateConstants() //Passes the struct to GPU. Without this, it would be useless.
	{
		dInfo?.SetPixelConstantBuffer(ref cBuffer);
	}
	
	//... the code from earlier
}
```
Now we add the constant buffer in the HLSL file. Now you can use these variables inside your shader (read only, not for writing).
```hlsl
cbuffer values : register(b0)
{
    float param1;
    float param2;
}

//... the code from earlier
```
As stated before, the values can be set via `Effect.SetValue()`. Here, we set the index to 1 so we're accessing Param2.
```csharp
testShader.SetValue(1, 2.5f);
```
Now, if you try to use the param2 in HLSL, you'll find out that param2 actually is set to 2.5f.
## Changing a bitmap's border size
A texture input doesn't necessarily have to end at its bitmap's borders. Sometimes, if you're sampling surrounding pixels, you have to sample outside the borders as well. Thankfully, you don't need to check if your sampling outside the valid range, because you can expand it.

Border expansion is a feature inside your shader class and normally hidden away from other code, however I've bound it to an input index of -1 which means you can set them using a Vector4, where X is the left border, Y is top, Z is right and W is bottom.
```csharp
testShader.SetValue(-1, new Vector4(5, 5, 5, 5)); //the bitmap's borders expand by 5 pixels on all sides
```
# How does it work?
The process of adding a constant buffer works exactly as shown here. In this case, nearly nothing was done on the library's side, except for the border expansion property.

The three strings in `PropertyBinding`'s parameters actually stand for the minimum, maximum and the default value, however, they don't do anything by themselves. It's another unused feature that was probably supposed to be in a node editor slider or something similar.
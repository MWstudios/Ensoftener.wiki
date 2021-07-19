# How to do it
Direct2D has the option to use float colors. However, of all components, only DeviceContext can work with them, which is pretty disappointing. You may not use float-based bitmaps, but there is a way to pass a float-based bitmap between multiple shaders and then render the result.
You'd be surprised that Direct2D actually doesn't differentiate from Blender's shading - Direct2D also has a node network of shaders, just not that visible. Each effect is a nodegraph by itself, so theoretically, if you were to nest multiple effects inside another effects, you could float pass floats between them with no problem.
And that's exactly how we're going to do this. Assume the following example, where `Shader1` contains `Shader2` and `Shader3`:
```csharp
public class Shader1 : ShadedEffectBase
{
	public Shader2 s1; //shaders nested inside a shader
	public Shader3 s2;
	
	static Guid sGuid = Guid.NewGuid();
	
	public Shader1() : base(sGuid) { }
	
	public static void Register(SharpDX.Direct2D1.Factory2 d2f, string csoShaderFile)
	{ SetShaderFile(csoShaderFile); d2f.RegisterEffect<Shader1>(); }
}
public class Shader2 : ShadedEffectBase
{
	static Guid sGuid = Guid.NewGuid();
	
	public Shader2() : base(sGuid) { }
	
	public static void Register(SharpDX.Direct2D1.Factory2 d2f, string csoShaderFile)
	{ SetShaderFile(csoShaderFile); d2f.RegisterEffect<Shader2>(); }
}
public class Shader3 : ShadedEffectBase
{
	static Guid sGuid = Guid.NewGuid();
	
	public Shader3() : base(sGuid) { }
	
	public static void Register(SharpDX.Direct2D1.Factory2 d2f, string csoShaderFile)
	{ SetShaderFile(csoShaderFile); d2f.RegisterEffect<Shader3>(); }
}
```
In `Shader1`, we'll have to manipulate the nodegraph so `Shader2` and `Shader3` become linked together. We'll leave `Shader1` out of the graph, as it's just a container for the other two.
SetGraph is a method each shader has but usually isn't necessary to modify. Now we'll be modifying it to suit our needs:
```csharp
public override void SetGraph(TransformGraph transformGraph)
{
	//Call SetGraph for the nested effects first, because they are never going to be called automatically.
	base.SetGraph(transformGraph); s1.SetGraph(transformGraph); s2.SetGraph(transformGraph);

	//Add both effects to Shader1's network.
	transformGraph.Clear(); transformGraph.AddNode(s1); transformGraph.AddNode(s2);

	//"EffectInputs" are Shader1's input bitmaps from when we normally call Effect.SetInput().
	transformGraph.ConnectToEffectInput(0, s1, 0);

	//Link s1's output to s2's first and only input, then set s2 as the final output of Shader1's network.
	transformGraph.ConnectNode(s1, s2, 0); transformGraph.SetOutputNode(s2);
}
```
Even though you're now using only one effect, you'll still have to register all three in the constructor. And even if Shader1 serves just as a container, you'll still have to give it a valid shader file. It can be any shader though, as it'll be never used.
```csharp
public Form1()
{
	Shader1.Register(Global.D2DFactory, "your shader.cso"); // dummy shader
	Shader2.Register(Global.D2DFactory, "your shader.cso");
	Shader3.Register(Global.D2DFactory, "your shader 2.cso");
	testShader = new Effect<Shader1>(Global.DCs[0]);
}
```
# How does it work?
On startup, Ensoftener sets all device contexts to have 32-bit float precision using the `RenderingControls` struct, which is an optional property of `DeviceContext`. Same thing also happens every time a render target is resized, that means every time the window size changes. The rest is implemented here, as the node linkage may vary based on your needs.
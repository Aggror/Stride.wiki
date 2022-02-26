The Stride Visual Studio Plugin adds:
* syntax highlighting for Stride `.sdsl` shaders  (formerly `.xlsl`)
* generates shader key files (`.sdsl.cs`) which create type definitions and ParameterKey values for the shader parameters
* generates shader effect files (`.sdfx.cs`)

Whenever you edit a shader file, the plug-in recompiles the C# key and effect files, so your C# code can reference elements necessary for your shader. 

The code generation happens by looking at your game version 
loading the Shader Compiler dependency in the game build, and running the shader compiler. 


The Visual Studio Plugin Code lives in: https://github.com/stride3d/stride/tree/master/sources/tools/Stride.VisualStudio.Package


Install the Stride Visual Studio extension by using the button in the Stride Launcher:

![image](https://user-images.githubusercontent.com/15093/81714085-8a1ecb80-942b-11ea-9ed6-cb3f3c706cec.png)

You can check that the Stride Visual Studio plugin is installed in Visual Studio by going to Extensions-> Manage Extensions, and looking for the Stride Extension. 

![image](https://user-images.githubusercontent.com/15093/81713511-d1588c80-942a-11ea-9a3a-8c7714f6f2d9.png)

![image](https://user-images.githubusercontent.com/15093/81713913-55ab0f80-942b-11ea-950f-b1bc9129b63b.png)



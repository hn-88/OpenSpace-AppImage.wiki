The following information is for those who are trying to run OpenSpace with software rendering instead of using an NVidia graphics card - which could be due to hardware incompatibility or unavailability. With software rendering, OpenSpace will run with lower framerates, but can be used for quick tests by using the `empty` profile and loading a limited number of assets. 

OpenSpace 0.22.x onwards seem to need a higher Mesa version for proper rendering. Ubuntu 22.04 with Mesa 23 renders a wireframe-like view, while Ubuntu 24.04 with Mesa 25 renders the same default scene without issues - though both complain about 
```
OpenGL (Shader Compiler) [Other] {1}	Error	0:2(12): warning: extension `GL_ARB_bindless_texture' unsupported in fragment shader
```
The 64-bit version of the compiler cannot use assembler.
Therefore, all assembly code has been translated into C/C++.

32-bit code can be compiled using assembler or without it.

To compile 32-bit code, with  the assembler you can set 
directive ENABLE_X86_ASM in the settings of the C/C++ preprocessor.


Convert asm to c/c++ files [Engine]:

=========================================

 Engine.cpp
 LocalDefine.h
 Sound/SoundMixer.cpp
 Ska/RMRender.cpp
 Models/RenderModel_View.cpp
 Network/CNetwork.cpp
 Network/NetworkMessage.cpp
 Network/CPacket.cpp
 Terrain/TRGenerate.cpp
 Rendering/RendMisc.cpp
 Base/Timer.cpp
 Base/CTString.cpp
 Base/Profiling.cpp
 Base/ErrorReporting.cpp
 Base/Assert.h
 Base/MemoryTracking.cpp // not used
 Base/StackDump.cpp // not used
 Base/Memory.h
 Math/Functions.h
 Math/Clipping.inl
 Math/Matrix12.h
 Light/LayerMixer.cpp
 Graphics/Gfx_Direct3D.cpp
 Graphics/TextureEffects.cpp
 Graphics/Color.cpp
 Graphics/OpenGL.h
 Graphics/Shader.cpp
 Graphics/Color.h
 Graphics/Gfx_Direct3D_Colors.cpp
 Graphics/Vertex.h
 Graphics/Graphics.cpp
 Graphics/Fog.cpp
 Graphics/DrawPort_RenderScene.cpp
 Gfx_OpenGL_Textures.cpp
 Gfx_Direct3D_Textures.cpp

=========================================


tx00100xt
Alexander Pavlov

https://github.com/tx00100xt

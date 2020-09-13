# 图形图像测试技术
## 图形API标准：OpenGL、OpenGL ES、Vulkan、Metal
## API指令流采集和回放工具
* [Renderdoc](https://github.com/baldurk/renderdoc)：
 
基本信息：
个人开源贡献者， 支持OpenGL、OpenGL ES、Vulkan三种图形API接口标准以及多种egl，擅长单帧数据采集和回放的调试

实现原理：
启动游戏时，通过跨进程调用，加载renderdoc.so，并在dllmain函数中完成对各API的hook注入，这个是应用级的拦截
回放时候，有renderdoc.apk进行回放，必须单帧回放

* [patrace](https://github.com/ARM-software/patrace)： 

基本信息：
ARM下面开源工具，支持OpenGL和OpenGL ES全量录制/回放工具，能够全量录制所有帧数据，但是在录制过程中会使游戏降帧，而且只能从开始录制，录制文件不支持切割和合并

实现原理：
通过把libEGL.so放到系统目录下，当游戏启动时候，直接加载新的so文件，而覆盖了系统so文件；
回放时候，有patrace.apk进行回放，必须从头开始回放

* [vktrace](https://github.com/LunarG/VulkanTools)： 

支持Vulkan全量录制工具，



* [GAPID](https://github.com/google/gapid)：

基本信息：由google提供的开源工具，用于pc和手机android系统上gpu调试用的，与renderdoc类似，支持opengl，opengl es和vulkan等API标准

实现原理：

* [AGI](https://github.com/google/agi)：  

基本信息：在GAPID基础上进行开发，针对android gpu调试专门分离出来的

实现原理： 




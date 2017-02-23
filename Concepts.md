### Models

+ Entity - Object's space properties
    - Vertex is a set of properties.
        * Required: Coordinates
        * Optional: Color, Normal information, Transparency/Texture ...
    - Surface is an interpolation of vertices.
    - Volume is an enclosed space constructed from surfaces.
+ Sampling - From virtual to pixel
    - Interpolation
    - Occlusion: sampling of depth.
    - Super-sampling: sampling density.
    - Texture mapping: sampling of UV image. Texture can be color, normal, etc.
    - Alpha compositing: sampling combination.
+ Material - Object's light properties
    - Reflection & Refraction
    - BRDF (bidirectional reflectance distribution function): 描述光在非透明表面的反射分布
    - Mirror vs Diffuse
    - Phong, Microfacet, Self-shadowing, Torrance-Sparrow
+ World - Coordinate System, Transformation
+ Light
    - Radiance
+ Camera
    - 透视变换矩阵
    - 更精细的模型：Lenses, Depth of Field, Exposure

### Tools

+ Monte Carlo: 随机化算法，可用于模糊阴影
    - [Path Tracing](http://cs.brown.edu/courses/cs224/papers/mc_pathtracing.pdf): 使用Monte Carlo计算渲染方程
+ Signal Processing and Sampling: 纹理渲染

### Framework

+ TODO: need graph

### Understanding Render

+ OpenGL/Direct3D is? CUDA is? Their relation?
+ 显示（display）其实是一个采样（sampling）的过程。
+ 锯齿（aliasing）：对（相对）高频信号采样不足（under-sampling）。
    - [例子1：锯齿三角形](http://15462.courses.cs.cmu.edu/fall2015/lecture/triangle/slide_033)。用 super-sampling 解决（增加采样）。
    - [例子2：纹理平面](http://15462.courses.cs.cmu.edu/fall2015/lecture/triangle/slide_048)
    - [例子3：旋转的轮子](http://15462.courses.cs.cmu.edu/fall2015/lecture/triangle/slide_045)
    - [例子4：纹理贴图](http://15462.courses.cs.cmu.edu/fall2015/lecture/texture/slide_042)。用平滑滤波（降低数据源频率），mipmap。
    - [原理](http://15462.courses.cs.cmu.edu/fall2015/lecture/triangle/slide_044)
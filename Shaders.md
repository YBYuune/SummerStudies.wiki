## HLSL vs GLSL
### Data types:

	float – normal float
	half – half precision float, values from -60,000 to 60,000
	fixed – low precision float, values from -2.0 to 2.0
	
	half4, fixed4, float4 = vec4 (or 2, or 3)
	half3x3, fixed3x3, float3x3 = 3x3 matrix

More info:

	https://anteru.net/blog/2016/mapping-between-hlsl-and-glsl/index.html

## Kernel Convolution
A kernel is a matrix that is multiplied into a pixel and it’s surrounding pixels and added together (convolution) to create neat effects like blurs and edge detection.

Example : Blur kernel \
![Blur Kernel](https://github.com/YBYuune/SummerStudies/wiki/images/shaders/0BlurKernel.png)

The way I implemented it was using arrays and looping through the elements adding it to a color that is returned by the ApplyKernel function.

PostProcessing.shader \
![PostProcessing.shader](https://github.com/YBYuune/SummerStudies/wiki/images/shaders/1PostProcessingShader.png)

The function takes in a kernel and the array of pixels surrounding and including the current fragment. The return value is the total accumulated value from the convolution process, giving you a single pixel with an effect applied to it.

![Sobel Kernel Application](https://github.com/YBYuune/SummerStudies/wiki/images/shaders/2BlurKernelEx.png) \
picture above is the result of a blur kernel applied

## Sobel

I wanted to make an effect that drew an outline on everything, but was more than just an outline of the mesh, I wanted it to outline every detail on screen. The way I achieved this is by using the Sobel kernels (pictured below)

![Original Image](https://github.com/YBYuune/SummerStudies/wiki/images/shaders/3Sobel1.png)
![Sobel applied](https://github.com/YBYuune/SummerStudies/wiki/images/shaders/4Sobel2.png)

Sobel convolves two 3x3 kernels (Gx & Gy), one for horizontal lines and one for vertical lines, with  the image to detect differences in color that would be considered an edge.

![Sobel math](https://github.com/YBYuune/SummerStudies/wiki/images/shaders/5SobelMath.png)


You get best results from this kernel if it is applied to an image that is in grayscale. The way I did it was by applying the grayscale during the convolution step to avoid needing to do it before hand since there’s no point in even applying the effect without grayscale.

PostProcessing.shader \
![PostProcessing.shader Sobel 1](https://github.com/YBYuune/SummerStudies/wiki/images/shaders/6SobelCode1.png)

Now that we have the edge detection done, we need to bring back the original color while keeping the outline we just produced. \
![PostProcessing.ahder Sobel 2](https://github.com/YBYuune/SummerStudies/wiki/images/shaders/7SobelCode2.png)

This is how I did it ^,  basically I inverse the outline color so I can change the outline color then inverse the Sobels output so I can apply the original colors.

## Cel Shading
To get the cel shaded effect I wanted I wrote a custom surface shader that uses my lighting model instead of one of unity’s built in ones. It takes NdotL, if its not facing the light, it gets no light, if it is at all, it gets all of the light. Same deal with attenuation, if there is any attenuation, it gets full attenuation.

![PostProcessing.shader Cel Shading](https://github.com/YBYuune/SummerStudies/wiki/images/shaders/8CelCode1.png)

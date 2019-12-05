Some notes for myself:
TODO: HoloLens Spatial Mapping + NavMesh at Runtime. Found this blog post in Japanese. Not the best, but will take a closer look later. https://tarukosu.hatenablog.com/entry/2017/04/23/183546 

## Notes
The first few Hololens related tutorials were probably using scripts from the deprecated holokit sdk. The newest SDK right now is the Mixed Reality Tool Kit V2 (https://github.com/microsoft/MixedRealityToolkit-Unity) and Azure Cloud Services (cognitive services). The code are similar, but the implementation is different, which makes everything very confusing and more time to familiarize with the core.
My approach right now is to follow the oficial hololens 1 tutorial by microsoft and supplement with tutorials by others on youtube. 
### 12/5/2019
Currently struggling to grasp Spatial Mapping and Spatial Understanding.
I was able to get something out of the MR Spatial 230 tutorial: https://docs.microsoft.com/en-us/windows/mixed-reality/holograms-230. However, it is just superficial understanding. This helps a bit more: https://docs.microsoft.com/en-us/windows/mixed-reality/spatial-mapping-in-unity. I will probably start another project with MRTK2 Spatial Understanding to see if I can figure out how to map and recognize only the floor. If I cant get much knowledge out of it. I will just dive in to this tutorial: https://tarukosu.hatenablog.com/entry/2017/04/23/183546.
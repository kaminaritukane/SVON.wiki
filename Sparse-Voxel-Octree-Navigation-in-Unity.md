# Overview
Many engines use Navigate Mesh for navigation, but it's only suitable for  scenes with 1 layer ( like on the ground ) or several layers ( like floors in a building ). For an open space scene, it’s hard to define how many layers can fill it.

Navigating in full three-dimensional environments where the agents are not constrained to the ground is quite a challenging problem space and is compounded when having to deal with very large, sparsely polulated volumes that have clusters of dense, complex regions.

Sparse Voxel Octree (SVO), which is a spatial structure used in graphics rendering, is optimaized for handling large, sparsely polulated regions. And with A* search algorigthm, they can represent flight navigation that is required by our Unity project.


# Theory
Briefly, in SVO, we seperate the whole space into small grids just like in typical Octree. The difference is the way the data are stored in memory.

In SVO, the data for each level of the tree are usually compacted together and stored in [Morton Code](https://en.wikipedia.org/wiki/Z-order_curve) order in memory. Nodes from each level of the octree are stored in theire own array, and the leaf nodes are stored in a separate array of 64-bit values.

Following figure privides a high-level illustration of how the data in SVO are arranged.
![svo](https://user-images.githubusercontent.com/3223585/82974415-89319080-a00c-11ea-82d4-a6bc2ff8cdcc.png)


Simple illustration of the arrangement of the nodes in a Sparse Voxel Octree. Each occupied node in a layer has eight children in the layer below it. The bottom-most layer maps directly onto the leaf node array. The leaf nodes, however, are not Octree nodes but simply a 64-bit integer representing a 4x4x4 voxel grid (also called subnode).

When dealing with massive environments, every bit of memory is important. Using pointers for links will mean that the data size will vary drastically between 32 bit and 64 bit operating systems. In order to control memory usage, offsets into arrays are used for the links instead of pointers.
Links are a general purpose way of referencing both an arbitrary node in the octree and an arbitrary voxel. They are used within the octree and in the A* search. 

The SVO only requires leaf nodes where collision geometry exists. A higher layer node that does not contain any collision geometry will not have any child nodes.

More detials about SVO can be found [here](http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter21_3D_Flight_Navigation_Using_Sparse_Voxel_Octrees.pdf).



# Implementation
[UESVON](https://github.com/midgen/uesvon), an UE4 plugin was writen using SVON. But it has many UE4 specific types/structs/containers/funtions, we can’t use it directly in Unity. So we rewrote it in C++ ( for performance consideration ) and added a C# wrapper, then we can use it in Unity.

We basically did following modifications on UESVON:

1. Types: Change UE4 specific types into C standard types. For example: 
FPlatformTypes::uint8 → unsigned char

2. Structs: Replace UE4 structs with custom C++ structs, and rewrite the functions in the struct. For example:
struct FVector → struct FloatVector

3. Containers: Use C++ standard containers instead of UE4 containers. Like:
TArray<int> → std::vector<int>

4. Functions: Use callback intead of calling UE4 funcitons directly. For example:
When detecting whether a node is blocked by geometry, UESVON called OverlapBlockingTestByChannel function to perform the detetion. We changed it to a callback function, which will be exactly be executed in Unity once it will called.


>     // UESVON
>     bool UWorld::OverlapBlockingTestByChannel(const FVector& Pos, 
>          const FQuat& Rot, 
>          ECollisionChannel TraceChannel, 
>          const FCollisionShape& CollisionShape, 
>          const FCollisionQueryParams& Params /* = FCollisionQueryParams::DefaultQueryParam */,
>          const FCollisionResponseParams& ResponseParam /* = FCollisionResponseParams::DefaultResponseParam */) const

>     // Callback, We only use box overlap checking in SVO
>     bool (*OverlapBoxBlockingTestFunc)(const FloatVector& pos, float boxRadius, int32_t layers)
 

And also, we found some bugs in UESVON and fixed them.


# How to use SVON in Unity
We wrote a SVON wrapper in C# and hided many detail about interaction with C++. So it’s very easy to use in Unity. We just need to do:

## 1. Initialization SVON: 

>     // voxelPower: the power of 2 indicating how many leafnodes on the edge
>     // For example, if the voxelPower is 3, then we will have 2^3=8 leafnodes on the edge
>     // meaning, totally we will have 8*8*8=512 leafnodes on layer0
>     SVONWrapper.Instace.InitializeVolume(voxelPower);

>     // You can also specify the Layers for collision overlaps detection
>     SVONWrapper.Instace.boxOverlapFlag = 1 << 8;
##   2. Generate volume ( nodes, leafnodes and links ):  
##  The generated volume can be reused by agents for path finding.

>     SVONWrapper.Instace.GenerateVolume();

##   3. Do pathfinding
## FindPath will return the path points once it found any path from startPos to targetPos.

>     Vector3 startPos = new Vector(0, 0, -100);
>     Vector3 targetPos = new Vector(0, 0, 100);
>     List<PathPoint> points = SVONWrapper.Instace.FindPath(startPos, targetPos);

##   4. Release SVON: Remember to release the SVON when you do not need it.

>     SVONWrapper.Instace.ReleaseVolume();

# Performance
Tested in a volume with size 32x32x32, and with voxel power = 3 (means 2 ^ 3 = 8 leafnodes on the edge, and 8 x 8 x 8 = 512 leafnodes on layer0, and 512 x 64 = 32768 voxels).

Build Tree: 0.009 second

1 Unit Pathfinding: 0.4 second

Pathfinding can be run asynchroniously, and maximally supports 1000 units in 20~30 FPS. ( While Mercuna support 200 Units )


# To do

1. C++ return error code instead of just true/false

2. Change to CMake project for Linux Server

3. Store generated nodes to a cache file, so large map can fast load them instead of generating everytime.

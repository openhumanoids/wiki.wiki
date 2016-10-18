### Concatenating Frames in Director
Frames in the director are 
```
t1 = transformUtils.frameFromPositionAndRPY([1,0,0],[0,0,0])
vis.showFrame(t1,'t1')
t2 = transformUtils.frameFromPositionAndRPY([0,0.2,0],[0,0,45])
vis.showFrame(t2,'t2')
```

**Don't use this.** This will result in t1 being changed including the drawn frame above
```
t1.PreMultiply()
t1.Concatenate(t2)
```

**make a deep copy** of t1 so that t1 is not modified:
```
t3 = transformUtils.copyFrame(t1)
t3.PreMultiply()
t3.Concatenate(t2)
vis.showFrame(t3,'t3')
```

### Config in Director

By the way, I figured out that if you use quotes to specify an empty cfg filename then Director correctly waits for the PARAM_UPDATE lcm message to get bot param settings from a log instead of reading from a file. This is required in order to get the correct config when replaying logs from the DRC finals era.

director --atlas_v5 -c ""

### Normals in Director

You can right-click a point cloud in Director and select "Arrow Glyphs" and it will draw normal arrows.  It computes normals using PCL and some default parameters.  It is calling this function defined in segmentation.py:

applyArrowGlyphs(polyData, computeNormals=True, voxelGridLeafSize=0.03, normalEstimationSearchRadius=0.05, arrowSize=0.02)

Instead, you can compute normals yourself and then call this function with computeNormals=False.  In that case it will draw the normals you have already assigned to the point cloud.  Also have a look at funcitons:

segmentation.normalEstimation(...)
segmentation.flipNormalsWithViewDirection(...)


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
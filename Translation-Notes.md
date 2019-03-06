# Working with SVGs

## Step 1 

Remove out-of-frame text *(need to figure out how I did this and run it against the en source images)*

https://shkspr.mobi/blog/2013/03/inkscape-cropping-svg-files-on-the-command-line/

Not this:
```
inkscape --verb=FitCanvasToDrawing --verb=FileSave --verb=FileClose *.svg
```
which rescaled the image to all items.


```
for i in *.svg; do inkscape --verb=FitCanvasToDrawing --verb=FileSave --verb=FileQuit "$i"; done
```

## 2 Move text on box layer to different layer

```
inkscape --select=text2993-6-16-1-6 --select=text2993-6-16-1-6-0 --select=text2993-6-16-1-6-3-1 --verb=LayerMoveToNext --verb=FileSave
```

EditSelectSameObjectType


## 3 If needed, Flip box layer (layer 2)

```
inkscape --select=g5019 --verb=EditSelectAll --verb=ObjectFlipHorizontally --verb=FileSave *.svg
```

```
for i in *.svg; do inkkscape --select=g5019 --verb=EditSelectAll --verb=ObjectFlipHorizontally --verb=FileSave --verb=FileQuit "$i"; done
```

## 4 regex/move replace inputs/outputs

regexxer works well
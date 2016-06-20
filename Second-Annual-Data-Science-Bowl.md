## Data Files

Each has the same contents but use different packaging methods.

In this dataset, you are given hundreds of cardiac MRI images in DICOM format. 
2D图片，一个心动周期内的大约30张图片
These are 2D cine images that contain approximately 30 images across the cardiac cycle. Each slice is acquired on a separate breath hold. This is important since the registration from slice to slice is expected to be imperfect.

The competition task is to create an automated method capable of determining the left ventricle volume at two points in time: after systole, when the heart is contracted and the ventricles are at their minimum volume, and after diastole, when the heart is at its largest volume.


　　射血分数：临床医生在评价病人的心功能时射血分数(ejection fraction，EF)是一个非常关键的指标。心脏在不停息地进行收缩舒张时才能发挥泵血的功能，心室舒张末期充盈量最大，此时心室的容积称为舒张末期容积。心室射血期末，容积最小，这时的心室容积称为收缩末期容积。舒张末期容积与收缩末期容积之差，即为搏出量。正常成年人，左心室舒张末期容积估计约为145ml，收缩末期容积约75ml，搏出量为70ml。可见，每一次心跳，心室内血液并没有全部射出。搏出量占心室舒张末期容积的百分比，称为射血分数。



I see more than one series at the same slice location. How should we deal with those cases? 

Generally, a slice location is repeated if there is an artifact on the images. You can use either slice but the odds are that the last slice at a given slice location is the best the technologist could acquire.

Some MRI images are not consistent (in size, shape, or structure). What should we do about these?

We have opted to include as many cases as possible in this dataset. As this is real data from many sources, it is bound to have some amount of unwanted variability. You should do your best to handle these files. Since this is a two stage competition and the test set may have unseen abnormalities, we recommend including some form of error catching as you write your code.

![](https://kaggle2.blob.core.windows.net/competitions/kaggle/4729/media/heart-illustration2-resized.jpg)
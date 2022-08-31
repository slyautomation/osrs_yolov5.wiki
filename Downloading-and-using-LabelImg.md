## Using screenshot loop to capture screen images for training model

if you need to capture images of the screen for the training model, open and run the script <a href src="https://github.com/slyautomation/osrs_yolov5/blob/main/screenshot_loop.py">screenshot_loop.py</a>

Make sure to change the settings to suit your needs:

```monitor = {"top": 40, "left": 0, "width": 800, "height": 640} # adjust to align with your monitor or screensize that you want to capture```

```img = 0 # used to determine a count of the images; if starting the loop again make sure to change this number greater than the last saved image e.g below img = 10```

![image](https://user-images.githubusercontent.com/81003470/149888866-39650aca-4e8c-4a28-a942-b71a78ca1c4b.png)

```mob = 'cow' # change to the name of the object/mob to detect and train for.```

Run the script, images will be saved under ```datasets/osrs```

![image](https://user-images.githubusercontent.com/81003470/150087109-95c4eff9-481e-4910-8b15-5675cadc38b6.png)


## Download and Install LabelImg
labelImg = https://github.com/heartexlabs/labelImg/releases

Click the link of the latest version for your os (windows or linux), i'm using <a href="https://www.dropbox.com/s/kqoxr10l3rkstqd/windows_v1.8.0.zip?dl=1">Windows_v1.8.0</a>.

![image](https://user-images.githubusercontent.com/81003470/149758998-1ce286e2-5fa2-4090-8c83-c5804d6fe630.png)

Open downloaded zip file and extract the contents to the desktop or the default user folder.

![image](https://user-images.githubusercontent.com/81003470/149759331-059482ec-117a-440a-addd-377985ccc85f.png)

![image](https://user-images.githubusercontent.com/81003470/149759738-73138ccb-9b96-45e8-b107-fa5228892279.png)

## Using LabelImg

Open the application lableImg.exe

![image](https://user-images.githubusercontent.com/81003470/149767095-48faad43-57c5-4aa9-9f24-b51829c2fb20.png)

Click on 'Open Dir' and locate the images to be used for training the object detection model. 

Also click 'Change Save Dir' and change the folder to the same location, this will ensure the yolo labels are saved in the same place.  

![image](https://user-images.githubusercontent.com/81003470/149889780-699427c7-c867-4c95-add8-8b5512dbf481.png)
 
if using the ```screenshot_loop.py``` script change the directory for both 'open Dir' and 'Change Save DIr' to the pycharm directory then to the ```osrs_yolov5/datasets/osrs``` folder.

![image](https://user-images.githubusercontent.com/81003470/150091706-db2f4f4a-2620-434c-8d69-97981fdf0327.png)

Click on the create Rectbox button or use the keyboard shortcut W, type the desired name for the annoted object and click ok.

![image](https://user-images.githubusercontent.com/81003470/150092537-fdb8936d-3f72-40d2-bfda-f82e8f2347cf.png)

The right section is all the annoted objects with the names and in the lower right section is the path to all the images in the current directory selected.


![image](https://user-images.githubusercontent.com/81003470/150092995-7acd1b77-0127-49dd-a2b6-5a523791b522.png)
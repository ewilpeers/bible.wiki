Welcome to the bible wiki!
To set-up website locally/cloud/android:
1. follow video instructions in aREADME folder

To set-up contrib env:
1. clone this repo and new-testament repo
2. get datasets via collab (xG_Collab) jupyter notebook


# windows setup:
1. download release to c:\ d:\ or w/e drive root. For example for c:
   - start -> write cmd -> right click -> run as administrator -> yes
   - there `cd \` (or multiple `cd ..` if \ is not on keyboard ez to find
   - then start download: (copy here and paste in that black window by pressing right mouse button there)
```sh
curl -LO https://github.com/ewilpeers/bible/releases/download/v1.0/bibele.zip
```
- when its done unzip the folder:
```bat
powershell -Command "Expand-Archive bibele.zip -DestinationPath ."
```
- then launch any index file
```bat
start g\1_Thessalonians\5.html#16
```
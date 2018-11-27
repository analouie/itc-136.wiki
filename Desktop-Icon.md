# Steps On How to Create a Desktop Icon

1. 
Cd Desktop

2. 
Vim stats.desktop

3. 
Enter Below Information:
> [Desktop Entry]
Version=0.1
Name=Stats
Comment= Hello ITC 136
Exec=/usr/bin/gnome-terminal -e "bash -c '/usr/local/bin/stats; bash'"
Icon=/home/aarredondo/Desktop/hellokitty.png
Terminal=false
Type=Application
Categories=Utility;Application;> 


4.
Esc :wq [enter]

5.
Find png image save to desktop

6.
chmod +x stats.desktop 

7.
sudo cp stats.sh /usr/local/bin/stats

8.
Git clone [github url]

9.
Cd itc-136/

10.
sudo cp stats.sh /usr/local/bin/stats

11.
sudo chmod +x /usr/local/bin/stats


[stats.desktop](https://github.com/analouie/itc-136/blob/master/stats.desktop)

[Icon Image](https://github.com/analouie/itc-136/blob/master/hellokitty.png)
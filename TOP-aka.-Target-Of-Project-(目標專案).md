# Project 1(專案 1):
Write a program called 1click2karaoke,exe aka. 12k.exe
> Just load the MV file and click [Make a Karaoke song] button, the program will using UVr to separate vocal and instrumental as 2 files. Then call ffmpeg.exe to mix the MV file and the instrumental file into a Karaoke song file.

# Project 2(專案 2):
Learn Aegisub to make Karaoke SubTitle
* Aegisub Lesson 10 by TJ FREE: https://youtu.be/4YTIaMeKXts?si=pqIaTC5BbWszUHp0
* https://github.com/MichiyamaKaren/aegisub-set-karaoke-style
* 經典的上下兩行卡拉OK字幕 (https://www.bilibili.com/read/cv18859297/)
![image](https://github.com/user-attachments/assets/5f3b0007-9518-4658-94a7-3794e0b0791e)

* 進唱提示
* Karaoke subtitle effect by word(跳入整個字) vs by character/letter(滑入單字)

<pre>
滑入[單字]效果 ([Character] effect)
跳入[整字]效果 ([Word] effect)

滑入字效果:
==========
指令：\K
(大寫的英文字母K)
指令：\kf (功能效果與\K相同)

打字效果:
========
指令：\k
(小寫的英文字母k)
</pre>

![image](https://github.com/user-attachments/assets/0a8bd4b0-fac0-4225-b0fb-bde5806517c3)

* Q1: How to deploy 2 Subtitle lines as same as the professional Karaoke Song did?
<del>
<pre>
Line1 (Left alignment)             Karaoke-Line1                     Karaoke-Line1-Standby    .......
       Line2 (Right alignment)           Karaoke-Line2-Standby             Karaoke-Line2      .......
</pre>
</del>

A1:<br>
By using "layer" aka. "Style" through the Styles Manager (Click Subtitle >> Styles Manager)<br>
![image](https://github.com/user-attachments/assets/322d5cb0-b035-4713-9588-3110941fd2de)
<pre>
將每行字幕交替設置形如K1/K2的樣式。 
若不同行的字幕的時間相互重疊（對應歌曲中多句歌詞同時唱的情況），
排在後面的字幕行的樣式會設置成K3/K4，
若有字幕和這兩層都重疊則依此類推。
</pre>
SOURCE: https://github.com/MichiyamaKaren/aegisub-set-karaoke-style

* You don't need the SubtitleEdit (https://github.com/SubtitleEdit/subtitleedit/releases) to do the video export, 
<del>you can just use VLC (https://www.videolan.org/vlc/) to do so</del>.

<del>By click on File > Stream > load media > Subtitle > Save as mp4 file</del><br>
You still need the SubtitleEdit.<br>
Open **AgiesubCreatedSubtitle.ass** by SubtitleEdit<br>
Then >> Load MV.mp4 >> Export to mp4 video embedded with subtitle to **MVwithSubtitle.mp4**<br>
Using UVr(https://github.com/Anjok07/ultimatevocalremovergui) to separate vocal only(人聲).mp3 and **instrumental(伴奏).mp3**<br>
Using mix2k.exe to mix **MVwithSubtitle.mp4** and **instrumental(伴奏).mp3** into MVwithSubtitle (DIY KTV).mkv<br>

The above is my Project 1(專案 1).

# Project 3(專案 3):
TBD
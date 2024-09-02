# Project 1(專案 1)
[How to use the 12k.exe?](https://github.com/charlihchen/DIY-Karaoke-subtitle/wiki/How-to-use-the-12k.exe%3F)

Write a program called **1click2karaoke.exe** aka. **12k.exe**
> Just load the MV file and click [Make a Karaoke song] button, the program will using <s>UVr</s> => Demucs to separate vocal(vocals.wav/vocals.mp3) and instrumental(no_vocals.wav or no_vocals.mp3) as 2 files. Then call ffmpeg.exe to mix the MV file and the instrumental(no_vocals.wav or no_vocals.mp3) file into a Karaoke song file.
<br>

![image](https://github.com/user-attachments/assets/5cd0fe66-b3ae-4e9a-8452-ea483bc16055)

Will check out the **Demucs** for the Project 1 after saw the posted by 唐睿.

Demucs : Music Source Separation

https://github.com/facebookresearch/demucs/blob/main/README.md

pip install demucs<br>
or<br>
If you just want to use Demucs to separate tracks, you can install it with **python -m pip install -U demucs**</br>
<pre>
To verify if Demucs is running, you can execute the command "demucs --help" in your command line interface (CLI). 
This command should display the help information for Demucs, including available options and usage instructions. 
If you see this information, it indicates that Demucs is properly installed and functioning.
</pre>
![image](https://github.com/user-attachments/assets/3609994c-bd14-44f0-a6a2-9178954332aa)

https://pytorch.ac.cn/audio/stable/tutorials/hybrid_demucs_tutorial.html

<pre>
# If you only want to separate vocals out of an audio, 
use `--two-stems=vocals` (You can also set to drums or bass)
</pre>
demucs --two-stems=vocals "audio.m4a"<br>
The separated result will save as .wav and within sub-folder called "separated"</br>
<pre>
\separated\htdemucs\audio\
no_vocals.wav
vocals.wav
</pre>
如果想要輸出為 MP3， 則要用參數 **--mp3**:<br>
demucs --two-stems=vocals --mp3 "audio.m4a"<br>

[唐睿] posted on [CrazyKTV 電腦卡拉OK系統社團]<br>
https://www.facebook.com/groups/1915014728785932/<br>
(Hunter KTV Converter v1.0軟體分享)<br>
前言：<br>
多年前Guo大有提供SpleeterGUI軟體非常好用，可以將Youtube下載的KTV影片的音軌去人聲後再併入原影片中達成雙音軌切換人聲及伴奏的KTV影片，不過後來該軟體已無維護更新無法使用了。剛好搭上現在AI的潮流，讓完全不懂Python的我透過與AI一問一答的方式花了約3天時間，中途反覆失敗及再次嘗試，完成這個KTV轉換程式(Hunter KTV Converter)<br>
Hunter KTV Converter功能說明：<br>
1. 將下載下來的影片檔(單軌)轉換成可唱歌的雙音軌(人生+伴奏)，讓使用者於歡唱時可自行切換<br>
2. 此程式使用的人聲分離模型是使用Demucs 最新的V4版本，是一種用於音樂源分離的深度學習模型，可將音軌分離成人聲、鼓、貝斯、其他樂器。<br>
3. 可批次處理多個mkv影片檔<br>
4. 實測處理單個影片檔約5分鐘左右，如有Nvidia卡支援CUDA則可以縮短至約25秒，時間節省非常多<br>
5. 有關程式環境安裝說明，我有把自己這幾天的安裝設定記錄做筆記下來，請參考「Hunter KTV Converter運行程式環境安裝設定.docx」<br>
Hunter KTV Converter軟體程式下載：<br>

https://drive.google.com/drive/folders/1eMyjn9yUiiRFSaAaiEWBdT-5ElaJFamv?usp=sharing&fbclid=IwZXh0bgNhZW0CMTAAAR1Ua_vkcuKcHx7VWumuBmNas2c8cFbwirUj9Z4zJfzvVUdqykU2JLRzw6U_aem_mMwSspEYaDXwt2ftf_aUCg

Error:<br>
<pre>
File "C:\Users\charl\anaconda3\lib\site-packages\torchaudio\_backend\utils.py", line 222, in dispatcher
    raise RuntimeError(f"Couldn't find appropriate backend to handle uri {uri} and format {format}.")
</pre>
Fix:<br>
pip install soundfile<br>
pip install --upgrade torchaudio<br>

<pre>
The default model was recently changed to `htdemucs` the latest Hybrid Transformer Demucs model. 
In some cases, this model can actually perform worse than previous models. 
To get back the old default model use `-n mdx_extra_q`.
</pre>
demucs **-n mdx_extra_q**<br>
<pre>
Separated tracks are stored in the separated/MODEL_NAME/TRACK_NAME folder. 
There you will find four stereo wav files sampled at 44.1 kHz: drums.wav, bass.wav, other.wav, vocals.wav 
(or .mp3 if you used the --mp3 option).
</pre>
demucs **--mp3**<br>

<pre>
demucs --two-stems=vocals --mp3 "黃小玫 SANDY HXM - 【海と光】（屏東で会おうね！Let's meet in Pingtung! 我們在屏東見吧！）.mp4"
</pre>
![image](https://github.com/user-attachments/assets/ae882794-9c2a-41b1-8623-ff804dae8074)

第一個要求是 torchaudio 和 torch:<br>
<pre>
import torch
import torchaudio
</pre>
<hr>
Thanks Andrew Sun who created the SmartToKTV_v1.0(智慧產生左伴右唱影片) that is accomplishing my goal of Project 1.<br>
You can download the file at [https://drive.google.com/drive/folders/1viFzki6_tiKWmdt3CA7kHqBEwm1vuBQ7?fbclid=IwY2xjawFCIPVleHRuA2FlbQIxMAABHdLe6Cy89Q5x5moYm5niM7Uc8y0yZiHDwBkQj-iYnBETH445Hk8rP3MWGA_aem_CQt73cIv7FrLNp6m8MHvBA](https://drive.google.com/drive/folders/1viFzki6_tiKWmdt3CA7kHqBEwm1vuBQ7?fbclid=IwY2xjawFCIPVleHRuA2FlbQIxMAABHdLe6Cy89Q5x5moYm5niM7Uc8y0yZiHDwBkQj-iYnBETH445Hk8rP3MWGA_aem_CQt73cIv7FrLNp6m8MHvBA)<br>
I wish my 12k.py or 12k.exe could do the drag and drop instead of browsing the input video file as SmartToKTV_v1.0 did<br>
BTW, Andrew's SmartToKTV_v1.0 is using spletter to extract(分離) vocal(人聲) and no-vocal(伴奏)<br>
It is nice DOS batch programming.<br>
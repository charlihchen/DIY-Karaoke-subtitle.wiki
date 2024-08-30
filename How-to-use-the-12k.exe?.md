# How to use the 12k.exe?
(12k stands for 1 click to Karaoke song)<br>
![image](https://github.com/user-attachments/assets/aafa41f9-1e53-4f61-91a7-a8be67879abf)

## Step 1: Download the 12k.exe and copy ffmpeg.exe over to have both file in the same folder
## Step 2: Make sure you have install Python on your PC
### Option 1: install from python.org : https://www.python.org/downloads/
### Option 2: install from Anaconda.com : https://www.anaconda.com/download/
## Step 3: Launch CLI prompt or Anaconda Prompt and cd to the folder
## Step 4: input "python 12k.py" to run the program

That is all.
<hr>
Your PC python environment for running the 12k.py will missing lots of module, don't panic.<br>
Just input **pip install "not found module name"** to install the module for python environment that required by 12k.py<br>
Keep installing those missed module and then re-run python 12k.py till no error.<br>

Here are those installations steps with screenshot that took while I test the 12k.py:<br>
Frist error popup:<br>
![image](https://github.com/user-attachments/assets/8013e886-69f0-4bcb-b4fe-4ce6155b2e63)

缺什麼就用 pip install 來裝什麼。<br>
===============================<br>
例如, 執行完 python 12k.py<br>
上面錯誤(Error)說缺 Demucs<br>
那就用pip install demucs 來裝 demucs<br>
<br>
(mix) (base) C:\Apps\Video\Mixer>pip install demucs<br>
![image](https://github.com/user-attachments/assets/847c9022-f3ed-4fe9-a060-71c7cdbb8397)

裝完後再執行python 12k.pyㄧ次。<br>

2nd Error:<br>
![image](https://github.com/user-attachments/assets/c8d62f64-5499-4e6c-8408-45a46b13669d)<br>
Runtime Error: Numpy is not available<br>


Downgrade numpy to <2 to fix the error.<br>
<s>(mix) (base) C:\Apps\Video\Mixer>pip install numpy<2</s><br>
(mix) (base) C:\Apps\Video\Mixer>pip install "numpy<2"<br>

裝完後再執行python 12k.pyㄧ次。<br>
  
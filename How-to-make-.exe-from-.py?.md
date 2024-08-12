# Q1: How to make .exe from .py?
## A1: By using pyinstaller.exe
Here is the command to make .exe from .py: 

**pyinstaller --onefile mix2k.py**

# Q2: Why you need to do the above process?
## A2: In case that you want the output file as .mp4 instead of the .mkv

Here is the python code to modify the .mkv in to .mp4:

        # Derive output file name from video file name
        base_name = os.path.splitext(os.path.basename(video_file))[0]
        output_file = f"{base_name} (DIY KTV).mkv"

You can also modify the appending word **(DIY KTV)** to your preferred.
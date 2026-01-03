# Project 3(專案 3)

Write an execute file for Windows and Mac OS to make a single Karaoke file from 2 KTV.mp4 with same video frame, but different audios(原唱 vs. 伴奏).

Here are those 2 ffmpeg commands:
==================================
#1. Normal KTV(左伴右唱):
ffmpeg -i video1.mp4 -i video2.mp4 
-filter_complex "[0:v]setpts=PTS-STARTPTS[vid]; 
[0:a]aresample=async=1[a0]; [1:a]aresample=async=1[a1]; 
[a0][a1]amerge[aout]; 
[aout]pan=stereo|**c0=c1|c1=c0**[aout_stereo]" 
-map "[vid]" -map "[aout_stereo]" -c:v libx264 -crf 18 -preset veryfast -c:a aac -b:a 192k 
-shortest final_two_input_stereo_swapped.mp4

Example:
ffmpeg -i "吳宗憲+溫嵐-屋頂(揚聲)(原唱).mp4" -i "吳宗憲+溫嵐-屋頂(揚聲)(伴奏).mp4" 
-filter_complex "[0:v]setpts=PTS-STARTPTS[vid]; 
[0:a]aresample=async=1[a0]; [1:a]aresample=async=1[a1]; 
[a0][a1]amerge[aout]; 
[aout]pan=stereo|**c0=c1|c1=c0**[aout_stereo]" 
-map "[vid]" -map "[aout_stereo]" -c:v libx264 -crf 18 -preset veryfast -c:a aac -b:a 192k 
-shortest "吳宗憲+溫嵐-屋頂(揚聲)_output.mp4"

#2. Irregular KTV(右伴左唱):
ffmpeg -i video1.mp4 -i video2.mp4 
-filter_complex "[0:v]setpts=PTS-STARTPTS[vid]; 
[0:a]aresample=async=1, aformat=sample_fmts=fltp:sample_rates=44100:channel_layouts=mono[ a0 ]; 
[1:a]aresample=async=1, aformat=sample_fmts=fltp:sample_rates=44100:channel_layouts=mono[ a1 ]; 
[a0][a1]amerge[aout]; 
[aout]pan=stereo|**c0=c0|c1=c1**[aout_stereo]" 
-map "[vid]" -map "[aout_stereo]" -c:v libx264 -crf 18 -preset veryfast -c:a aac -b:a 192k 
-shortest final_two_input_stereo.mp4

Example:
ffmpeg -i "吳宗憲+溫嵐-屋頂(揚聲)(原唱).mp4" -i "吳宗憲+溫嵐-屋頂(揚聲)(伴奏).mp4" -filter_complex "[0:v]setpts=PTS-STARTPTS[vid]; [0:a]aresample=async=1, aformat=sample_fmts=fltp:sample_rates=44100:channel_layouts=mono[ a0 ]; [1:a]aresample=async=1, aformat=sample_fmts=fltp:sample_rates=44100:channel_layouts=mono[ a1 ]; [a0][a1]amerge[aout]; [aout]pan=stereo|**c0=c0|c1=c1**[aout_stereo]" -map "[vid]" -map "[aout_stereo]" -c:v libx264 -crf 18 -preset veryfast -c:a aac -b:a 192k -shortest "吳宗憲+溫嵐-屋頂(揚聲)_output.mp4"
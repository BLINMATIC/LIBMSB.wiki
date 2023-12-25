# Setup
To run this library, You need:
1) YT-DLP  
2) FFMPEG  

Once you installed these, go to the `Config.py` file and edit lines 9 and 10  
9) YT Dlp Path  
10) FFMPEG Path  
Simply change the lines from `os.path.join(START_PATH, "...")` to `os.path.join(START_PATH, "your/path/to/binary")`

If you have any of these programs saved to the PATH, you can replace `os.path.join(START_PATH, "...")` with `"command"`
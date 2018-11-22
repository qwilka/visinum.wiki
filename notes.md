source activate py3  

### Python package
https://packaging.python.org/tutorials/distributing-packages/  
https://github.com/pypa/sampleproject/blob/master/setup.py  
https://pypi.python.org/pypi?%3Aaction=list_classifiers  
https://pypi.org/project/Visinum/  

source activate py3  
python setup.py sdist  
python setup.py bdist_wheel  
twine upload dist/*  

### Python 
# Windows paths: https://stackoverflow.com/a/46011113  
root_folder = os.path.join(pathlib.Path.home(), "Downloads")  
https://medium.com/@ageitgey/python-3-quick-tip-the-easy-way-to-deal-with-file-paths-on-windows-mac-and-linux-11a072b58d5f  
urllib.parse.quote("Table of Contents")  
https://stackoverflow.com/questions/1436703/difference-between-str-and-repr   
https://stackoverflow.com/questions/11875770/how-to-overcome-datetime-datetime-not-json-serializable  

### git
https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/  
https://github.com/github/gitignore/blob/master/Python.gitignore  

git init  
git add  
git commit -m "first commit"  
git remote add origin git@github.com:qwilka/visinum.git  
git push -u origin master  


### dynamic prog
https://docs.python.org/3/whatsnew/3.6.html  
https://dev.to/dawranliou/writing-descriptors-in-python-36  

### video
https://ffmpeg.org/ffmpeg.html  
http://ffmpeg.org/ffmpeg-filters.html#select_002c-aselect  
https://superuser.com/questions/391257/extracting-one-of-every-10-frames-in-a-video-using-vlc-or-ffmpeg  
https://superuser.com/questions/1009969/how-to-extract-a-frame-out-of-a-video-ffmpeg  
http://dranger.com/ffmpeg/ffmpeg.html video Player in less Than 1000 Lines  
fmpeg -ss 10.16 -vsync vfr -i "/home/develop/Projects/data/Skarv_2013/VisualWorks/Projects/18-F-5824_(SKL52)  /9821/DATA_201308151543410/201308151543410@Port.mpg" -y -frames:v 1 -qscale:v 1 ms10160_%03d.jpg  
ffmpeg -i "/home/develop/Projects/data/Skarv_2013/VisualWorks/Projects/18-F-5824_(SKL52)/9821/DATA_201308151543410  /201308151543410@Port.mpg"  -vf "select=between(t\,149.08\,150.0)" -vsync vfr -qscale:v 1  t00000_%03d.jpg  
# https://stackoverflow.com/questions/32117353/ffmpeg-how-to-get-start-time-and-start-pst-to-0  
# https://superuser.com/questions/1167726/video-file-with-timestamps-starting-at-gt-zero-with-ffmpeg  
https://github.com/kkroening/ffmpeg-python  
http://trac.ffmpeg.org/wiki/FilteringGuide  
https://wiki.multimedia.cx/index.php/FFmpeg_filter_HOWTO   
https://en.wikibooks.org/wiki/FFMPEG_An_Intermediate_Guide/image_sequence  
https://ffmpeg.org/ffmpeg-utils.html  expression  
*limit to one*  
ffmpeg -i "/home/develop/Downloads/data/Skarv_2013/VisualWorks/Projects/18-F-5824_(SKL52)/9821/DATA_201308151543410  /201308151543410@Port.mpg"  -vf "select=gte(t\,0.0)*not(gte(n\,1))" -start_number 0  -vsync vfr -qscale:v 1  t00000_%03d.jpg  
https://trac.ffmpeg.org/wiki/FFprobeTips  
https://www.ffmpeg.org/doxygen/3.0/structAVStream.html#ad63fb11cc1415e278e09ddc676e8a1ad  
https://askubuntu.com/questions/110264/how-to-find-frames-per-second-of-any-video-file/110269  

### misc
pandas.to_datetime(13514400)  # convert timestamp  
https://en.wikipedia.org/wiki/Signal-flow_graph  
https://frictionlessdata.io/software/  

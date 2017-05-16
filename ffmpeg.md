* 将一组图片生成视频 
```
ffmpeg -threads 2 -y -i image-%8d.jpg out.mp4
```
## convert command is in package imagemagick
### For single file conversion
>     convert -resize 50% -quality 99 IMG_20160623_203259.jpg output.jpg

### For converting more than one file in a folder
>     for i in $(ls *jpg)
>     do
>       fnam=$(basename -s .jpg $i)
>       convert -resize 25% -quality 99 $i ${fnam}_u.jpg
>       mv ${fnam}_u.jpg ${fnam}.jpg
>     done`



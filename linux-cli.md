# linux-cli

## find
>find
>find /home -mmin     +60             在/home下查60分钟前改动过的文件    
>find     /    -mmin    -5            查找在系统中最后5分钟里修改过的文件    
>>-amin n   查找系统中最后N分钟访问的文件    
>>-atime n  查找系统中最后n`*`24小时访问的文件    
>>-cmin n   查找系统中最后N分钟被改变文件状态的文件    
>>-ctime n  查找系统中最后n`*`24小时被改变文件状态的文件    
>>-mmin n   查找系统中最后N分钟被改变文件数据的文件    
>>-mtime n  查找系统中最后n`*`24小时被改变文件数据的文件   


>netstat -anp 查询端口号

## scp
`scp root@IP:srcFILE  destFILE`

`split -C 10m data.log d_[suffix] `

## less    
>/字符串：向下搜索“字符串”的功能	
>?字符串：向上搜索“字符串”的功能	
>n：重复前一个搜索（与 / 或 ? 有关）	
>N：反向重复前一个搜索（与 / 或 ? 有关）	
>b  向后翻一页	
>d  向后翻半页	
>h  显示帮助界面	
>Q  退出less 命令	
>u  向前滚动半页	
>y  向前滚动一行	
>空格键 滚动一行	
>回车键 滚动一页	
>[pagedown]： 向下翻动一页	
>[pageup]：   向上翻动一页    



   

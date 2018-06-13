转自：http://blog.csdn.net/y1196645376/article/details/52492294

参考：https://www.7-zip.org/sdk.html

LZMA 官网下载地址：http://www.7-zip.org/sdk.html

GZIP 官网下载地址 ：http://icsharpcode.github.io/SharpZipLib/


下面我主要是给出一个例子讲解如何使用这两个压缩库：

using UnityEngine;  
using System.Collections;  
using YZL.Compress.GZip;  
using YZL.Compress.LZMA;  
public class Test : MonoBehaviour {  
  
  
    /// <summary>  
    /// 请使用异步压缩或者解压。  
    /// </summary>  
    void OnGUI()  
    {  
        if (GUI.Button(new Rect(Screen.width/2 - 210 , 200, 140, 80), "LMZA压缩文件"))  
        {  
            LZMAFile.CompressAsync(Application.dataPath   "/music.mp3", Application.dataPath   "/music.lzma", null);  
        }  
  
        if (GUI.Button(new Rect(Screen.width / 2   70, 200, 140, 80), "GZIP压缩文件"))  
        {  
            GZipFile.CompressAsync(Application.dataPath   "/music.mp3", Application.dataPath   "/music.gzip", null);  
        }  
        if (GUI.Button(new Rect(Screen.width / 2 - 210, 320, 140, 80), "LMZA解压文件"))  
        {  
            LZMAFile.DeCompressAsync(Application.dataPath   "/music.lzma", Application.dataPath   "/lzmamusic.mp3", null);  
        }  
        if (GUI.Button(new Rect(Screen.width / 2   70, 320, 140, 80), "GZIP解压文件"))  
        {  
            GZipFile.DeCompressAsync(Application.dataPath   "/music.gzip", Application.dataPath   "/gzipmusic.mp3", null);  
        }  
    }  
}  

值得注意：如果你要使用上面的代码，你要保证你的工程目录中也有跟我一样位置的一个music.mp3文件。函数调用都是传入两个地址和一个回调委托。前两个参数好理解，就是源文件路径和经过操作后的存储路径。第三个参数是进度回调委托。类型为 public delegate void ProgressDelegate(long fileSize, long processSize);

fileSize：表示文件总大小,processSize：表示进度当前大小。processSize / fileSize 就表示整个操作的进度了。

支持进度回调就可以干很多事情了，比如：在压缩的时候可以显示进度条等等。

void ShowProgress(long all,long now)  
{  
     double progress = (double)now /all;  
     Debug.Log("当前进度为: "  + progress);  
}  

值得注意的事情是：因为有两个压缩方式GZIP和LZMA，在实际工程中只会选其一。

那么就根据需要选择：

LZMA压缩方式：Compress.Info.dll和Compress.LZMA.dll 文件   

或者  

GZip压缩方式：Compress.Info.dll和ICSharpCode.SharpZipLib.dll 文件



也不要将两个压缩方式压缩的文件混用，也就是说其一压缩后的文件，请不要用另一种方式尝试去解压！！



以上内容基本上介绍完了压缩库怎么使用，下面介绍一下文件夹打包工具。

打包需要的库文件：Compress.UPK.dll    

if (GUI.Button(new Rect(Screen.width / 2 - 210, 440, 140, 80), "UPK打包文件夹"))  
{  
    UPKFolder.PackFolderAsync(Application.dataPath   "/picture", Application.dataPath   "/picture.upk", ShowProgress);  
}  
if (GUI.Button(new Rect(Screen.width / 2   70, 440, 140, 80), "UPK解包文件夹"))  
{  
    UPKFolder.UnPackFolderAsync(Application.dataPath   "/picture.upk", Application.dataPath   "/", ShowProgress);  
} 

Welcome to the KapwingAPI wiki!


```vb.net
    Function Video2GIF(VideoUrl As String, Optional startT As Single = Nothing, Optional endT As Single = Nothing) As Task(Of JSON.JSON_TrimVideoFinal)
    Function ResizeVideo(VideoUrl As String, ResizeTemplate As KClient.ResizeTemplateEnum, BackgroundColor As Drawing.Color, Optional startT As Single = Nothing, Optional endT As Single = Nothing) As Task(Of JSON.JSON_TrimVideoFinal)
    Function TrimVideo(VideoUrl As String, startT As Single, endT As Single) As Task(Of JSON.JSON_TrimVideoFinal)
    Function SpeedVideo(VideoUrl As String, Speed As KClient.SpeedEnum, Optional startT As Single = Nothing, Optional endT As Single = Nothing) As Task(Of JSON.JSON_TrimVideoFinal)
    Function OperationStatus(VideoID As String) As Task(Of JSON.JSON_OperationStatus)
    Function DownloadVideoAsStream(VideoID As String, Optional ReportCls As IProgress(Of ReportStatus) = Nothing, Optional _proxi As ProxyConfig = Nothing, Optional TimeOut As Integer = 60, Optional token As Threading.CancellationToken = Nothing) As Task(Of IO.Stream)
    Function DownloadVideo(VideoID As String, FileSaveDir As String, FileName As String, Optional ReportCls As IProgress(Of ReportStatus) = Nothing, Optional _proxi As ProxyConfig = Nothing, Optional TimeOut As Integer = 60, Optional token As Threading.CancellationToken = Nothing) As Task
    Function RenameVideo(VideoID As String, NewName As String) As Task(Of Boolean)
    Function VideoMetadata(VideoID As String) As Task(Of JSON.VideoMetaData)
    Function Image2Video(ImageUrl As String, VideoDurationInSec As Integer, VideoRatio As KClient.VideoRatioEnum, VideoPosition As KClient.VideoPositionEnum) As Task(Of JSON.JSON_TrimVideoFinal)
    Function ListVideos() As Task(Of JSON.JSON_ListVideos)
    Function DeleteVideo(VideoID As String) As Task(Of Boolean)
    Function OriginalVideoMetadata(VideoUrl As String) As Task(Of JSON.JSON_OriginalVideoMetadata)
    Function UserInfo() As Task(Of JSON.JSON_UserInfo)
```
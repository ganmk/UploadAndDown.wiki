Welcome to the UploadAndDown wiki!
# 使用步骤：
 1. 下载代码
 2. 发布打包
 3. dotnet UploadAndDown.dll
 4. 使用http://ip:port/FileAPI/Upload from data 上传文件，返回参数包含随机id
 5.  使用http://ip:port/FileAPI/GetFile?id=随机的id 获取该文件，在你想显示的地方显示啦。
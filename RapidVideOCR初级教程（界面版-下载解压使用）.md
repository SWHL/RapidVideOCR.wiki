#### 引言
- 考虑到提取视频字幕的小伙伴大多不是程序员行当，为了降低使用门槛，特此推出界面版的RapidVideOCR Desktop.
- RapidVideOCR Desktop需要搭配VideoSubFinder使用。它们两个关系如下图所示：
    ```mermaid
    flowchart LR
       A(VideoSubFinder) --提取字幕关键帧--> B(RapidVideOCR)  --OCR--> C(SRT)
   ```

#### [VideoSubFinder使用教程](https://blog.csdn.net/shiwanghualuo/article/details/129174857)

#### RapidVideOCR Desktop使用教程
1. 下载对应平台的**RapidVideOCR Desktop**压缩包
   - [Github下载](https://github.com/SWHL/RapidVideOCR/releases/tag/v2.1.7)
   - QQ群共享文件下载，QQ群号：706807542， 或者扫码加入：
    <div align="center">
        <img src="https://github.com/SWHL/RapidVideOCR/releases/download/v2.0.1/QQGroup.jpg" width="25%" height="25%" align="center">
    </div>
2. 解压zip包，双击`RapidVideOCR.exe`（以Windows平台为例）
3. 界面如下图所示：

<img width="375" alt="image" src="https://github.com/SWHL/RapidVideOCR/assets/28639377/47fef4d4-ec88-4474-a360-839039b0ac9b">  <img width="375" alt="image" src="https://github.com/SWHL/RapidVideOCR/assets/28639377/5fe7eea6-30a7-4ef7-86a5-1b68b5f44778">

4. 界面各个部分介绍
  - RapidVideOCR:
    - 图像目录：指的是**VideoSubFinder**软件生成的**RGBImages**或者**TXTImages**目录，必须是这两个目录之一
    - 保存路径：识别转换后的结果，包括srt文件和txt文件
    - 叠图识别：勾选后，识别速度会变快。准确率可能差些
  - VideoSubFinder + RapidVideOCR:
    - VSF exe路径：本地安装的VideoSubFinder全路径，例如:`G:\ProgramFiles\VideoSubFinder_6.10_x64\Release_x64\VideoSubFinderWXW.exe`
    - 视频目录：想要提取硬字幕的视频所在目录
    - 保存路径：保存提取结果的目录
5. 上述都填好之后，点击OK按钮，即可开始识别。
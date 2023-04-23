### 引言
- 本篇文章旨在帮助不会python编程的小伙伴，快速使用RapidVideOCR视频硬字幕提取工具。
- 可以运行的操作系统: Windows | Mac | Linux
### 配置环境
#### 1. 安装VideoSubFinder软件（用于提取字幕关键帧）
-  [[RapidVideOCR周边] VideoSubFinder提取字幕关键帧教程](https://blog.csdn.net/shiwanghualuo/article/details/129174857?spm=1001.2014.3001.5501)
#### 2. 安装python软件（用于运行RapidVideOCR）
1. 下载python安装包
	- 打开python官网 → https://www.python.org，选择自己系统进入下载界面（VideoSubFinder工具目前只有Windows的）
![在这里插入图片描述](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/f84f80ea219d499c85f04d9cc65f15d9~tplv-k3u1fbpfcp-zoom-1.image)
2. 找到自己想要的版本，以python 3.10.7 为例。如果网速下载较慢的话，可以加入RapidVideOCR QQ群（706807542），群文件获取。
![在这里插入图片描述](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/1da753bb29d94673b5e0f5c150b0be1c~tplv-k3u1fbpfcp-zoom-1.image)
3. 下载完成之后，双击打开这个exe，即可开始准备安装。点击自定义安装，选择安装位置。同时，记得勾选最后一项`Add Python 3.10 to PATH`
![在这里插入图片描述](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/07ba78472a5c427799f5f3a4f7731347~tplv-k3u1fbpfcp-zoom-1.image)
4. 直接点击下一步
![在这里插入图片描述](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/6505a5bb502b4cd8b36b1fcb91519e6f~tplv-k3u1fbpfcp-zoom-1.image)
5. 勾选改路径
![在这里插入图片描述](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/51eff2b5abea49f9809272174003593c~tplv-k3u1fbpfcp-zoom-1.image)
6. 点击Install，等待安装完毕即可。
![在这里插入图片描述](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/2817d968b9104d66945ae5961b138fb5~tplv-k3u1fbpfcp-zoom-1.image)
7. Win + r 输入`cmd`，回车，进入命令窗口
![在这里插入图片描述](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/4c36e082526f42e5b27a3cbe64040241~tplv-k3u1fbpfcp-zoom-1.image)
8. 输入python，看是否出现类似下图样子，如出现，证明安装成功
![在这里插入图片描述](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/ae6d409544a84b8a836c049617cc6823~tplv-k3u1fbpfcp-zoom-1.image)
声明：以上部分图像来自[终极保姆教程之安装python的教程_3.10.7版本](https://www.cnblogs.com/zyc-666/p/16689739.html)

9. 添加`Scripts`目录到环境变量中
	-  Win + q 输入“编辑” → 点击**编辑系统环境变量**
![在这里插入图片描述](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/ea0372d1b5b34e779f4d22f7edc92658~tplv-k3u1fbpfcp-zoom-1.image)
	- 打开**环境变量** → **用户变量** → **Path** → **编辑**
 ![在这里插入图片描述](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/519f0cfdf54b455393481ec39502f2af~tplv-k3u1fbpfcp-zoom-1.image)
- 新建Python安装目录下的Script目录路径，如下图所示，记得点击保存哈。
![在这里插入图片描述](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/653f958450984174ac160dbecc9a849c~tplv-k3u1fbpfcp-zoom-1.image)
#### 3. 安装RapidVideOCR工具
1. Win + r 输入`cmd`，回车，进入命令窗口
![在这里插入图片描述](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/6929cec8114c4da49530d42b4c09bb64~tplv-k3u1fbpfcp-zoom-1.image)
2. 输入`pip install rapid_videocr -i https://pypi.douban.com/simple/` 安装RapidVideOCR
![在这里插入图片描述](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/fe11d46332ef4585a532814aa47af730~tplv-k3u1fbpfcp-zoom-1.image)
3. 测试是否安装成功，输入`rapid_videocr -h`,如果出现类似下图输出，则说明安装成功。
![在这里插入图片描述](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/ff7b12fa05884794be5d143c9d9f69af~tplv-k3u1fbpfcp-zoom-1.image)
4. 使用
	- 命令行使用
		1. Win + r 输入`cmd`，回车，进入命令窗口
		2. 输入`rapid_videocr -i RGBImages -s result -m concat`。其中`RGBImages`为VideoSubFinder软件生成，可以自定义，例如：`G:\ProgramFiles\_self\RapidVideOCR\test_files\RGBImages` 等等。	 
		![在这里插入图片描述](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/0c1595a3816a40948cda6b56dd3b8d59~tplv-k3u1fbpfcp-zoom-1.image)
	- 脚本使用
	   1. 在桌面上新建TXT文件，命名为`rapid_videocr.py`，注意后缀名改为`*.py`。
	   2. 用记事本打开，将以下代码拷贝到`rapid_videocr.py`里面
		   ```python
		   from rapid_videocr import RapidVideOCR
	
			# RapidVideOCR有两个初始化参数
			# is_concat_rec: 是否用单张图识别，默认是False，也就是默认用单图识别
			# concat_batch: 叠图识别的图像张数，默认10，可自行调节
			# out_format: 输出格式选择，[srt, txt, all], 默认是 all
			# is_print_console: 是否打印结果，[0, 1], 默认是0，不打印
			extractor = RapidVideOCR(is_concat=False, out_format='all', is_print_console=False)
			
			# Windows: 路径前加了一个r
            rgb_dir = r'G:\ProgramFiles\_self\RapidVideOCR\test_files\RGBImages'

            # Linux/Mac写法如下
			rgb_dir = 'test_files/TXTImages'
			
			save_dir = 'result'
			extractor(rgb_dir, save_dir)
		   ```
		   
		3. 更改`rgb_dir` 后面的目录为VideoSubFinder生成的`RGBImages`目录路径。
			- Windows: 路径前加了一个**r**
		    	```python
		           rgb_dir = r'G:\ProgramFiles\_self\RapidVideOCR\test_files\RGBImages'
		         ```
           - Linux / Mac写法如下：
		    	```python
		           rgb_dir = 'test_files/TXTImages'
	         ```
	     4. `Win + r` 打开终端输入以下代码，回车执行即可。
	     ![在这里插入图片描述](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/aeb65297af9841b491d6b7e57e517c91~tplv-k3u1fbpfcp-zoom-1.image)
### 写在最后
- 至此就可以正确提取字幕，并生成srt文件了。
- 详情参见[RapidVideOCR](https://github.com/SWHL/RapidVideOCR)
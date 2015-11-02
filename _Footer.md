ethank Framework
onework
本地运行

安装nodejs；

安装bower和grunt：npm -g install bower grunt-cli；

获取项目源码：git clone <项目地址>；

进入项目源码目录；

安装node modules：npm install；

安装JS库：bower install；

运行项目：grunt server在本地8000端口启动server，并在默认浏览器打
开起始页面；

编码规范

文件命名: 小写，中划线分隔；

文件格式：utf-8无BOM；

代码缩进：tab, 4个空格的大小；

变量：驼峰式写法，如: userName；

类名：头字母大写，如：UserModel；

MVC所涉及的类，需要增加类型后缀，如：DetailView, JobsPageView, UserCollection；

文件命名: 小写，中划线分隔，如: user-item-view.js, user-model.js；

页面视图类的文件名全部为index-page-view.js；

普通视图类的文件名全部为“-view.js”结尾；

对于this的别名，请使用：var self = this；
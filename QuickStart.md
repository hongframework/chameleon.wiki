 这里以window启动chameleon为例
## 开始之前
 * 安装java环境：jdk1.7及以上版本，配置有JAVA_HOME与path保证javac，java命令可用
 * 安装maven：maven3.0.0及以上版本，配置环境变量保证mvn命令可用
 * 新建一个mysql库：本地或远程准备一个可读写的mysql url地址，例如：jdbc:mysql://localhost:3306/chameleon
 * java IDE（可选）： 我这里使用的是IntelliJ IDEA，如果仅想简单使用，可不用IDE

## 下载
* 压缩包下载：点击[这里](https://github.com/hongframework/chameleon/releases)，选择最新release版本进行下载
* git下载：通过git进行源码下载，https://github.com/hongframework/chameleon.git 
* 修改chameleon数据库地址：extension/src/main/filters/dev.properties，例如：  
        `jdbc.url=jdbc:mysql://localhost:3306/chameleon`  
        `dbc.user=root`  
        `jdbc.password=`
* 修改目标项目生成路径：extension/src/main/resources/hframe.properties，例如：  
        `target_project_base_path=D\:/my_workspace/`
## 启动与配置  
##### 1. 启动
* 脚本启动： 双击[/build/startup.bat](https://github.com/hongframework/chameleon/tree/master/build/startup.bat)
* IDE中启动： 在IDE中对com.hframework.deployer.webcontaner.HFrameworkBootstrap.java main方法启动  
##### 2. 登录  
默认账号: admin  
默认密码: admin  

##### 3. 配置
###### 配置步骤如下：  
    1. 新建项目
    2. 新建项目
    3. 新建数据库
    4. 常用实体添加
    5. 新建实体
    6. 新建数据集
    7. 项目设置
    8. DB变更
    9. 代码生成
    10. 页面生成
    11. 菜单生成
    12. 项目启动  

[入门教程（配置）](http://v.youku.com/v_show/id_XMzA5NTg0OTc4NA==.html?spm=a2h3j.8428770.3416059.1)

##### 4. 启动
###### 启动：  
   ![启动](https://github.com/hongframework/wiki-images/blob/master/operate/%E5%8F%91%E5%B8%83%E5%90%AF%E5%8A%A8.png)
###### 启动后：
![启动中](https://github.com/hongframework/wiki-images/blob/master/operate/%E5%8F%91%E5%B8%83%E5%90%AF%E5%8A%A8%E4%B8%AD.png)
##### 5. 验证
   [入门教程（验证）](http://v.youku.com/v_show/id_XMzA5NTg2MzIzNg==.html?spm=a2h3j.8428770.3416059.1)

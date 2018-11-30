# 准备工作
- 1、下载jar包

由于作者太懒，所以没有发布到`maven`仓库，所以你需要下载`jar`文件，下载路径在[这里](https://github.com/cuitpanfei/import/releases)。
选择则你中意的版本，然后下载它到本地。

- 2、依赖jar到项目中。
    
    (1)、maven项目建议使用如下方式依赖：
    首先，将下载的jar文件打包
    ```cmd
    mvn install:install-file -Dfile=xxx-0.0.2-SNAPSHOT.jar -DgroupId=com.pfinfo -DartifactId=import -Dversion=0.0.2-SNAPSHOT
    ```
    
    然后引入依赖到pom.xml
    ```xml
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot</artifactId>
    </dependency>
        
    ```
    
    (2)、其他项目依赖方式
    
    如：idea中，直接依赖。
    
    File -> Project Structure（快捷键 Ctrl + Alt + Shift + s），点击Project Structure界面左侧的“Modules”显示下图界面
    
    ![addJar4idea](img/addJar4idea.PNG)

- 3、根据模板创建模板类
    例如，`excel`模板如下:
    
    |终端名称（唯一）|终端标识（唯一）|版本号|规格|终端型号
    |---|---|---|---|---
    |pf-01|aba-pf|v1.0|230*40|pf
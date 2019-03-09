```
1. OpenJDK 选择

🙆 BUILD_RUNTIMES 1.6,1.7,1.8(默认),1.9,10,11

2. OracleJDK 选择

🙆BUILD_ENABLE_ORACLEJDK 启用ORACLEJDK 
BUILD_ORACLEJDK_URL 默认为空 ORACLEJDK下载路径 文本

3. 全局环境变量

4. WEB服务选择

🙆BUILD_RUNTIMES_SERVER tomcat7,tomcat8,tomcat85(默认),tomcat9,jetty7,jetty9

5.Maven选择
🙆BUILD_MAVEN_RUNTIMES 3.0.5 3.1.1 3.2.5 3.3.1 3.3.9(默认版本)

6. 高级构建

🙆BUILD_MAVEN_MIRROR_DISABLE  禁用Maven mirror功能
BUILD_MAVEN_MIRROR_OF 示例：*
BUILD_MAVEN_MIRROR_URL Maven Mirror 示例：maven.goodrain.me
BUILD_MAVEN_CUSTOM_OPTS Maven构建参数 示例：-DskipTests
BUILD_MAVEN_CUSTOM_GOALS Maven构建全局参数 示例：clean dependency:list install
BUILD_MAVEN_SETTINGS_URL Maven配置地址 文本
BUILD_MAVEN_JAVA_OPTS 示例：-Xmx1024m
```
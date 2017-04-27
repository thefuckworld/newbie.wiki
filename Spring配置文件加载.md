我们知道Spring或者Spring MVC的容器是在web.xml中进行配置的。也会指定容器加载的配置文件。
如果没有指定Spring容器，那么默认的Spring容器是XmlWebApplicationContext。

配置文件需要判断两个规则：一是是否以“classpath*:”开头，另外一个是其后的字符串是否包含“?”和“*”的通配符。
如果后面包含通配符与，那么就会将这个匹配路径分成两部分：rootDirPath和subPattern。
如：classpath*:/config/spring-context*.xml
那么：rootDirPath = classpath*:/config/
     subPattern = spring-context*.xml

然后根据类加载器加载rootDirPath的目录，得到其对应的资源目录：
如：URL {file:/E:/workspace/project/WEB-INF/classes/config/}
然后解析这个资源目录的协议为file，于是就利用文件系统的方式得到目录：
E:/workspace/project/WEB-INF/classes/config/下的所有文件：
然后拿这些文件和spring-context*.xml去做匹配，得到符合条件的文件。

当然还可能在lib下存在目录/config/的文件：
如：URL {jar:/test-1.0.0.jar?/config/}
这样都会以jar的方式去解析这个文件，得到jar包下相应目录下的所有文件，然后与spring-context*.xml去作匹配。
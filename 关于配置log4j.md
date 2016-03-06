首先说说log4j是个什么gui——是Apache的开源项目是一个功能强大的日志组件,提供方便的日志记录。
主要写一下关于log4j.properties的配置
主要参考了http://www.codeceo.com/article/log4j-usage.html这篇文章。其中的这个
 <listener>
    <listener-class>
        org.springframework.web.util.Log4jConfigListener
    </listener-class>
    </listener>
这段配置好像比不可少，否则还是会报og4j:WARN No appenders could be found for logger

(org.springframework.context.support.ClassPathXmlApplicationContext).

log4j:WARN Please initialize the log4j system properly.
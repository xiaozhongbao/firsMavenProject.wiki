主要写一下关于log4j.properties的配置
主要参考了http://jingyan.baidu.com/article/ce09321b5632612bff858fcd.html这篇文章。其中的这个
 <listener>
    <listener-class>
        org.springframework.web.util.Log4jConfigListener
    </listener-class>
    </listener>
这段配置好像比不可少，否则还是会报错
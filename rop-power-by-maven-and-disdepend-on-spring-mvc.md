这两天仔细学习了Maven，现在已经将ROP转换为maven的格式了，而且将rop脱离Spring MVC,单独可用，此外 
ROP更加模式化，可以通过RopServlet的配置指定URI，会话管理、appKey的密钥管理皆可定制。简要变更日志如下： 

* 1.ROP已经改为maven的项目组织方式；
 
* 2.ROP不依赖Spring MVC,是一个JAR包就可以了； 

* 3.rop-sample演示了如何使用ROP包；

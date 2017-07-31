
##### Spring与SpringMVC扫描各自的包
&emsp;&emsp;Spring与SpringMVC整合要注意的是，Spring容器与SpringMVC容器是两个容器，存在父子关系，SpringMVC容器在Spring容器里面，SpringMVC容器可以访问Spring容器里面的bean，反之则不行，所以最好将Spring的配置文件和SpringMVC的配置文件分开。另外根据官方推荐，SpringMVC与Spring整合时，SpringMVC容器中放Controller层的bean，Spring容器中则放除了Controller之外的bean。官方推荐配置如下
> SpringMVC配置文件

        <!-- 启动自动扫描，use-default-filters默认为true，当此属性为true时，include-filer会失效，
        他不仅会扫描include-filter包含的内容，还会去扫面其他内容，所以要关闭默认属性-->
        <context:component-scan base-package="com.pgb" use-default-filters="false">
            <!-- 制定扫包规则 ,只扫描使用@Controller注解的JAVA类 -->
            <context:include-filter type="annotation" expression="org.springframework.stereotype.Controller"/>
        </context:component-scan>

> Spring配置文件

        <context:component-scan base-package="com.pgb">
		    <context:exclude-filter type="annotation" expression="org.springframework.stereotype.Controller"/>
	    </context:component-scan>


##### Spring和hibernate整合
在Spring和Hibernate整合时，在`SessionFacotory`中配置`org.springframework.orm .hibernate3.annotation.AnnotationSessionFactoryBean`这个类，在`spring-hibe
rnatexxx.jar`中有这个类但是没有`setPackagesToScan`这个方法，在`spring-ormxxx.j
ar`中也有这个类，而且有`setPackagesToScan`这个方法，如果同时包含这两个jar包，在eclipse IDE中运行单元测试不会报错，但是发布在tomcat中运行时就会报各种bean无法被装配的错误。显然解决方法就是去掉`spring-hibernate.jar`这个包


##### HibernateTemplate相关
HibernateTemplate中的delete()方法，在执行时会被翻译成：  
`delete from t_user where id=?`  
所以delete()方法是根据id来删除的。


##### 在使用load方法时出现org.hibernate.LazyInitializationException: could not initialize prox
Hibernate中的get方法不论是否开启延迟加载都会一次加载所有基本数据类型属性的值，而load则不同，开启延迟加载后load（id），返回的对象会被Hibernate加一个壳(持久化上下文中没有缓存该对象的前提下)，拦截所有非id属性的访问操作（getter，setter调用），只有id属性中有实际值（其实就是你调用load方法时传的那个），在session没有关闭的之前，如果访问除id外的其他属性才会发sql语句去查询，你这个错误就是因为在当前session关闭以后访问由load（）加载的对象的非id属性，此时Hibernate尝试通过当前session发sql查询，但发现session已经关闭，这样才会报错。   


有两种方法解决这种问题

1.  在load后调用对象的get方法时保证当前session不要关闭 
2.  当前session关闭后用session.update(obj)方法将该对象重新关联到新的session中，再用Hibernate.initialize(Obj)初始化该对象中的属性（嵌套持久化对象属性不能保证也被加载）
在hibernate3以前，我们获取Session会频繁的open和close，与Spring整合之后可以使用hibernateTemplate来管理Session，来保证获取的Session始终是同一个，但是这样做我们的dao层就严重的于Spring耦合，不利于代码的迁移。自从hibernate 3.0.1后，`SessionFactory`添加了`getCurrentSession()`方法来获取与当前线程绑定的`Session`。这样我们可以通过这个方法，使hibernate与Spring解耦。
值得注意的是，在整合的过程中，通过getCurrentSession()方法获取的Session，并不是由Spring管理的Session，所以还是需要为DML语句来提交事务，否则将会抛出异常。但是可以通过在配置hibernate属性`hibernate.current_session_context_class`时，注入`org.springframework.orm.hibernate3.SpringSessionContext`来指定与线程绑定的Session，这样的Session就可以使用Spring的事务管理了。
```
<prop key="hibernate.current_session_context_class">org.springframework.orm.hibernate3.SpringSessionContext</prop>
```
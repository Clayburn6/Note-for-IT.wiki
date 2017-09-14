### 一对多、多对一的三种关联方式
说明：角色和权限是一对多的关系，角色和用户也是一对多的关系。
#### 1. OneToMany单向关联  
会产生中间表，，此时可以用`@OnetoMany` `@Joincolumn(name=" ")`避免产生中间表，并且指定了外键的名字。关系为One方维护，Many方不用添加任何维护关系的代码，生成的数据库表中，Many一方会自动加一个外键关联One方的键。
具体代码如下
```
// Role.java
@Entity  
@Table(name = "t_role")  
public class Role {  
    
    /**该角色拥有的权限**/
    @OneToMany
    @JoinColumn(name="permission_id")
    private Set<Permission> permissionSet;
    /**哪些用户具有这个权限**/
    @OneToMany
    @JoinColumn(name="user_id")
    private Set<User> userSet;
    // 省略getter和setter
}  
```
#### 2. ManyToOne单向关联
不产生中间表，可以用`@Joincolumn(name="  ")`来指定生成外键的名字，外键在Many的一方表中产生。Many方维护关系，One方不用添加维护关系的代码。  
具体代码如下：
```
@Table(name = "t_user")  
@Entity  
public class User {  
    // ...
    private Date createDate;
    @ManyToOne
    Role role;
    // 省略setter和getter
}

@Entity  
@Table(name = "t_permission")  
public class Permission {  
    // ...
    @ManyToOne
    Role role;
    // 省略setter和getter
}

```
#### 3. OneToMany、ManyToOne的双向关联   
如果不在@OneToMany中加mappedy属性就会产生中间表，与@OneToMany一起使用此时通常在@ManyToOne的注解下再添上注解@Joincolumn(name=" ")来指定外键的名字，多的一方为关系维护端
具体代码如下
```
@Entity  
@Table(name = "t_role")  
public class Role {  
    
    /**该角色拥有的权限**/
    @OneToMany(mappedBy="role") // mappedBy="many方外键的属性"
    private Set<Permission> permissionSet;
    /**哪些用户具有这个权限**/
    @OneToMany(mappedBy="role") // mappedBy="many方外键的属性"
    @JoinColumn(name="user_id")
    private Set<User> userSet;
    // 省略getter和setter
}  

@Table(name = "t_user")  
@Entity  
public class User {  
    // ...
    private Date createDate;
    @ManyToOne
    @JoinColumn(name="role_id")
    Role role;
    // 省略setter和getter
}

@Entity  
@Table(name = "t_permission")  
public class Permission {  
    // ...
    @ManyToOne
    @JoinColumn(name="role_id")
    Role role;
    // 省略setter和getter
}

```
三种方式都会产生如下表结构如下
```
mysql> desc t_role;
+-------------+--------------+------+-----+---------+----------------+
| Field       | Type         | Null | Key | Default | Extra          |
+-------------+--------------+------+-----+---------+----------------+
| id          | int(11)      | NO   | PRI | NULL    | auto_increment |
| description | varchar(255) | YES  |     | NULL    |                |
| name        | varchar(255) | YES  |     | NULL    |                |
+-------------+--------------+------+-----+---------+----------------+
```
```
mysql> desc t_user;
+------------+--------------+------+-----+---------+----------------+
| Field      | Type         | Null | Key | Default | Extra          |
+------------+--------------+------+-----+---------+----------------+
| id         | int(11)      | NO   | PRI | NULL    | auto_increment |
| createDate | datetime     | YES  |     | NULL    |                |
| deleteFlag | bit(1)       | YES  |     | NULL    |                |
| password   | varchar(255) | YES  |     | NULL    |                |
| username   | varchar(255) | YES  |     | NULL    |                |
| user_id    | int(11)      | YES  | MUL | NULL    |  foreign key   |
+------------+--------------+------+-----+---------+----------------+
```
```
mysql> desc t_permission;
+---------------+--------------+------+-----+---------+----------------+
| Field         | Type         | Null | Key | Default | Extra          |
+---------------+--------------+------+-----+---------+----------------+
| id            | int(11)      | NO   | PRI | NULL    | auto_increment |
| description   | varchar(255) | YES  |     | NULL    |                |
| token         | varchar(255) | YES  |     | NULL    |                |
| url           | varchar(255) | YES  |     | NULL    |                |
| permission_id | int(11)      | YES  | MUL | NULL    |  foreign key   |
+---------------+--------------+------+-----+---------+----------------+
```
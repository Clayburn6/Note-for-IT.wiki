### 一对多、多对一的三种关联方式
说明：角色和权限是一对多的关系。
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

### 一对一关联
#### 1. OneToOne单向  
在维护关联关系的一方添加一个外键,而不是用第三张表,通过@JoinColumn注解实现
```
@OneToOne //JPA注释： 一对一 关系
@JoinColumn(name="card_id" )// 在pepole中，添加一个外键 "card_id"，对应IdCard的主键
private IdCard idCard;
```
#### 2. OneToOne双向
在维护关联关系的一方添加一个外键， 在被关系维护端的实体声明mappedBy属性
```
//由于，husband 是这个一对一的关系的主控方，所以，在husband表中添加了一个 wife 的外键。
//通过这个外键来维护 people和pet的一对一关系，而不是用第三张码表。这个是通过@JoinColumn注释实现的。
@OneToOne //JPA注释： 一对一 关系
@JoinColumn(name="wife_fk" )// 在husband中，添加一个外键 "wife_fk"
private Wife wife;
```
```
//mappedBy 注释:指定了，这个实体是被关系维护端的那个属性所维护。
//在本例中，Wife实体是被 Hhusband实体中的外键“wife”所维护。
@OneToOne(mappedBy="wife")
private Husband husband;
```
### 多对多关联
说明：用户和角色是多对多关系
#### 1. ManyToMany单向  
可以从在设置了关联关系的一方获取另一方的数据 但是反过来不行  
用一个Set集合来保存User中的Role列表，`@ManyToMany`表示这是一个多对多关系.`@JoinTable`用来设置中间表，`name="user_role"`中间表的名称，`joinColumns={@JoinColumn(name="userId")}`,设置当前实体在中间表中的映射，也就是说在中间表中设置一个字段叫user_id，指向当前user表的id；`inverseJoinColumns={@JoinColumn(name="roleId")}设置对方实体在中间中的映射，也就是说在中间表中设置一个字段role_id，指向对方表(role表)的id。这时中间表有两个字段，都是外键，分别与两张表的主见关联。
```
@ManyToMany
@JoinTable(name="user_role",
    joinColumns={@JoinColumn(name="user_id")},
    inverseJoinColumns={@JoinColumn(name="role_id")})
private Set<Role> getRoles() {
       return roles;
}
```
#### 2. ManyToMany双向  
建立中间表的映射策略，建立中间表分别引入俩边的主键作为外键。通过中间表映射俩个表之间的关系。
```
@ManyToMany(cascade=CascadeType.ALL)
@JoinTable(name="user_role",joinColumns= {@JoinColumn(name="user_id")},
    inverseJoinColumns= {@JoinColumn(name="role_id")})
private Set<Role> roles;
```
```
@ManyToMany(cascade = CascadeType.ALL, mappedBy = "roles")
@LazyCollection(LazyCollectionOption.EXTRA)
private Set<User> users;
```
这里mappedBy = "roles" 是将主控方交给了合作方资产
@LazyCollection(LazyCollectionOption.EXTRA) 集合具有延迟性，并且所有的操作都会尽量避免加载集合。

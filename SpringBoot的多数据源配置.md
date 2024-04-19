# SpringBoot的多数据源配置   
+ 在pom.xml中添加依赖
```
<dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-jdbc</artifactId>
        </dependency>

        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <version>8.3.0</version>
        </dependency>
        <dependency>
            <groupId>org.mybatis.spring.boot</groupId>
            <artifactId>mybatis-spring-boot-starter</artifactId>
            <version>2.1.3</version>
        </dependency>
```

+ 在application.yml中配置数据源信息
```
testdata:
  datasource:
    ds1:
      max-lifetime: 1600000
      keepalive-time: 90000
      driver-class-name: com.mysql.cj.jdbc.Driver
      jdbcUrl: jdbc:mysql://localhost:3306/test?characterEncoding=utf-8&serverTimezone=UTC&useSSL=true
      username: root
      password: toor
      pool-name: testpool-1

    ds2:
      max-lifetime: 1600000
      keepalive-time: 90000
      driver-class-name: com.mysql.cj.jdbc.Driver
      jdbcUrl: jdbc:mysql://localhost:3306/test2?characterEncoding=utf-8&serverTimezone=UTC&useSSL=true
      username: root
      password: toor
      pool-name: testpool-2
```

+ 在Resources目录创建mybatis-config.xml文件
```
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>

</configuration>
```

+ 配置ds1数据源
```
@Configuration
public class MybatisDs1Config {

    @Bean(name = "ds1")
    @ConfigurationProperties(prefix = "testdata.datasource.ds1")
    public DataSource ds1Datasource() {
        return new HikariDataSource();
    }

    @Bean
    public SqlSessionFactoryBean sqlSessionFactory1(@Qualifier("ds1") DataSource dataSource) {

        SqlSessionFactoryBean sqlSessionFactoryBean = new SqlSessionFactoryBean();
        sqlSessionFactoryBean.setDataSource(dataSource);
        sqlSessionFactoryBean.setConfigLocation(new ClassPathResource("mybatis-config.xml"));
        return sqlSessionFactoryBean;
    }

    @Bean
    public MapperScannerConfigurer mapperScannerConfigurer1(){

        MapperScannerConfigurer msc = new MapperScannerConfigurer();
        msc.setSqlSessionFactoryBeanName("sqlSessionFactory1");
        msc.setBasePackage("cn.com.frantest.springboot.springboottest.ds1.mapper");
        return msc;
    }

    // 配置事物
    @Bean("transaction1")
    public DataSourceTransactionManager transactionManager1(@Qualifier("ds1") DataSource dataSource) {
        DataSourceTransactionManager manager = new DataSourceTransactionManager();
        manager.setDataSource(dataSource);
        return manager;
    }

}
```

+ 配置ds2数据源
```
@Configuration
public class MybatisDs2Config {

    @Bean(name = "ds2")
    @ConfigurationProperties(prefix = "testdata.datasource.ds2")
    public DataSource ds2Datasource() {
        return new HikariDataSource();
    }

    @Bean
    public SqlSessionFactoryBean sqlSessionFactory2(@Qualifier("ds2") DataSource dataSource) {

        SqlSessionFactoryBean sqlSessionFactoryBean = new SqlSessionFactoryBean();
        sqlSessionFactoryBean.setDataSource(dataSource);
        sqlSessionFactoryBean.setConfigLocation(new ClassPathResource("mybatis-config.xml"));
        return sqlSessionFactoryBean;
    }

    @Bean
    public MapperScannerConfigurer mapperScannerConfigurer2(){

        MapperScannerConfigurer msc = new MapperScannerConfigurer();
        msc.setSqlSessionFactoryBeanName("sqlSessionFactory2");
        msc.setBasePackage("cn.com.frantest.springboot.springboottest.ds2.mapper");
        return msc;
    }
    
    // 配置事物
    @Bean("transaction2")
    public DataSourceTransactionManager transactionManager1(@Qualifier("ds2") DataSource dataSource) {
        DataSourceTransactionManager manager = new DataSourceTransactionManager();
        manager.setDataSource(dataSource);
        return manager;
    }
}
```

+ 建立实体类

+ 建立ds1数据源的mapper类和mapper.xml，包名务必与数据源中配置的一致
```
// UserMapper.class
public interface UserMapper {

    List<User> findAll();
}

// UsersMapper.xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">

<mapper namespace="cn.com.frantest.springboot.springboottest.ds1.mapper.UserMapper">

    <select id="findAll" resultType="cn.com.frantest.springboot.springboottest.ds1.entity.User">
        select * from user;
    </select>

</mapper>
```

+ 建立ds2数据源的mapper类和mapper.xml，包名务必与数据源中配置的一致
```
// UsersMapper.class
public interface UsersMapper {

    List<Users> findAll();

    void insertUsers(Users users);
}

// UsersMapper.xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">

<mapper namespace="cn.com.frantest.springboot.springboottest.ds2.mapper.UsersMapper">

    <select id="findAll" resultType="cn.com.frantest.springboot.springboottest.ds2.entity.Users">
        select * from user;
    </select>

    <insert id="insertUsers" parameterType="cn.com.frantest.springboot.springboottest.ds2.entity.Users">
        insert into user(id, username) values (#{id}, #{username});
    </insert>

</mapper>
```

+ 建立ds1数据源Service的实现类
```
// Ds1Service.class
@Service
public class Ds1Service {

    @Autowired
    private UserMapper userMapper;

    public List<User> getAll() {

        return userMapper.findAll();
    }

}
```

+ 建立ds2数据源Service的实现类
```
// Ds2Service.class
@Service
public class Ds2Service {

    @Autowired
    private UsersMapper usersMapper;

    public List<Users> getAll() {

        return usersMapper.findAll();
    }

    @Transactional(value = "transaction2")
    public void insertUser(Users users) {
        usersMapper.insertUsers(users);
        if (users.getId() % 2 == 0) {
            throw new RuntimeException("事务测试");
        }
    }

}
```

+ 然后调用Service即可

参考链接：[MyBatis整合Springboot多数据源实现](https://juejin.cn/post/7220797267715522615)



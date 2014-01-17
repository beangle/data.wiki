使用beangle-data-conversion进行数据库转换，可以将数据、约束、索引、序列进行转换到目标数据库上。
例如按照如下的配置保存到sample.xml文件上，将oracle数据库中的数据转换到h2上。

````
<?xml version="1.0" encoding="UTF-8"?>
<conversion>
  <source>
    <db>
      <dialect>org.beangle.commons.jdbc.dialect.OracleDialect
      </dialect>
      <driver>oracle.jdbc.driver.OracleDriver</driver>
      <url>jdbc:oracle:thin:@localhost:1521:orcl</url>
      <user>username</user>
      <password>password</password>
      <props>
        <prop name="remarksReporting" value="true" />
      </props>
    </db>
    <tables lowcase="true" index="true" constraint="true">
      <includes>*</includes>
      <excludes></excludes>
    </tables>
  </source>

  <target>
    <db>
      <dialect>org.beangle.commons.jdbc.dialect.H2Dialect</dialect>
      <driver>org.h2.Driver</driver>
      <url>jdbc:h2:~/yourh2db</url>
      <user>sa</user>
      <password></password>
    </db>
  </target>
</conversion>
````

然后使用java -cp lib/* org.beangle.data.conversion.ConvertReactor\$ sample.xml即可
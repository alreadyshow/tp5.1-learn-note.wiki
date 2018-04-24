### 出现  `No input file specified.  `  
是由于rewriteRule 匹配规则错误导致  
改写规则为 `RewriteRule ^(.*)$ index.php?/$1 [QSA,PT,L]`  
即可解决  

### 出现 `SQLSTATE[3D000]: Invalid catalog name: 1046 No database selected`   
在进行 数据库动态链接测试时 出现的错误  
```
$result1 = Db::connect('db_config1')->query('select * from user where id = 1');
dump($result1);

```
未报错  
返回值为：  
```
array(1) {
  [0] => array(6) {
    ["id"] => int(1)
    ["order_id"] => int(1945922)
    ["mobile"] => int(2147483647)
    ["created_at"] => string(19) "2018-04-23 17:41:00"
    ["updated_at"] => string(19) "0000-00-00 00:00:00"
    ["status"] => int(0)
  }
}
```
而如果使用connect之后没有query或者说，没有直接使用  
```
Db::connect('db_config1');
$res = Db::name('user')
     ->where('id',1)
     ->find();
dump($res);
```
返回值为：  
```
[10501] PDOException in Connection.php line 650
SQLSTATE[3D000]: Invalid catalog name: 1046 No database selected
```
修改：  
```
$res = Db::connect('db_config1',true)->name('user')
                    ->where('id',1)
                    ->find();
                dump($res);
```
返回结果正常  
错误原因在：动态连接数据库的`connect`方法仅对当次查询有效。  
添加一个博客链接，有关于[动态链接数据库](https://blog.csdn.net/zhengzizhi/article/details/76685777)

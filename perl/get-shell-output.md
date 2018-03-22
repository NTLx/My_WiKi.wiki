# Perl 获取shell命令的执行结果

方法有很多: 

- 输出再读取的方式

重定向shell的标准输出或标准错误输出到某临时文件，然后再从临时文件中读出执行结果。 

> 这个办法的好处是可以把标准输出和标准错误输出分开保存！ 

- 设置变量的方式

```perl
my $res = `ls`; 
```

> 这种方法很直接，也很想shell 

- 文件句柄的方式

```perl
open( my $fh, "ls |") or die "$!"; 
while ( <$fh> ) { 
print; 
} 
```

> 把管道用起来，比较新颖。

## 参考：

[直接来源](http://blog.csdn.net/zxf20063033/article/details/7792191)

[间接来源](http://edu.gimoo.net/a/201206/4fe465498e5b2.shtml)
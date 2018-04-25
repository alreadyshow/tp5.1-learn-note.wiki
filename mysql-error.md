```angular2html
INSERT INTO `user` (`order_id` , `mobile` , `created_at` , `status`) VALUES (1444222 , 13322233311 , '2018-04-25 14:56:32' , 0) 

```
提示超出储存范围

```angular2html
#1264 - Out of range value for column 'mobile' at row 1

```
在我的数据设计中，mobile的数据类型为int(11)为什么会储存失败呢？  
当我把储存的数据长度调整为10位时，我发现不报错啦  
而且int(12)并不能储存11位长度的数据  
那么int(11)和int(12)有什么区别呢？  
我在网上找到了这篇文章  
如果有遇到同样困惑的小伙伴希望对你们也有所帮助  
<a href="https://blog.csdn.net/allenjay11/article/details/76549503">https://blog.csdn.net/allenjay11/article/details/76549503</a>  

> 当我们在选择使用int的类型的时候，不论是int(3)还是int(11)，它在数据库里面存储的都是4个字节的长度，在使用int(3)的时候如果你输入的是10，会默认给你存储位010,也就是说这个3代表的是默认的一个长度，当你不足3位时，会帮你不全，当你超过3位时，就没有任何的影响。

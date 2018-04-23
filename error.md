出现  `No input file specified.  `  
是由于rewriteRule 匹配规则错误导致  
改写规则为 `RewriteRule ^(.*)$ index.php?/$1 [QSA,PT,L]`  
即可解决  

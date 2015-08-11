# Amazon Web Services パターン別構築・運用ガイドの正誤表

***

## 初版
### P176

9行  
誤  
　_◆test.htmlの編集_  
正  
　_◆index.htmlの編集_  

12行  
誤  
　_test.html_  
正  
_index.html_  

### P345　
図3-9-3 Cognitoを利用したユーザ認証とアクセス認可の仕組み  
誤  
_トークン符号_  
正  
_トークン付与_  

### P403
リスト5-2-1   
誤  
```
[general]
state_file =/var/log/message
```
正  
```
[general]
state_file = /var/lib/awslogs/agent-state
```
記述として正しいのはこちらだが、
そもそも、[general]は/etc/awslogs/awslogs.conf に記述されているので、awscli.confには記載しない
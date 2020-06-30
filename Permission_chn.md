# temi 权限

为了更好地保护用户隐私以及temi的数据安全，权限机制应运而生。这有点像Android中的动态权限申请机制，当你要访问或修改一些敏感信息时，需要动态的申请这些权限。

## 检查是否有权限

``` Java
void checkSelfPermission();
```

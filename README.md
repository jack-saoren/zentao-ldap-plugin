# zentao-ldap-plugin
禅道ldap插件，适用20.x版本，已测试，插件根据 https://github.com/luzi2000/zentao-ldap 修改

###  禅道20版本插件开发注意事项

+ 页面由以前的php混合html修改成了[zin框架](https://openzui.com/zin/guide/)开发，页面目录从**view**换成**ui**

+ 页面的js默认加载路径是：插件目录/js/方法名.ui.js，必须遵循这样的路径，不然手动引入也不生效

+ 页面跳转方法：https://www.zentao.net/book/api/1164.html

+ 模块扩展方法：https://www.zentao.net/book/extension-dev/ext-model-1334.html

+ 自定义扩展模块无法调用ldap中的config配置，默认是调用的全局config（配置路径config/ext/，但是当调用$this->loadModel('ldap')引用模块后会覆盖全局config，原因不明
+ 需覆盖module/user/model.php中checkNeedModifyPassword方法，避免首次登录修改密码，造成死循环

  


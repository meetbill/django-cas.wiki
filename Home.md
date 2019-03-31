## 使用
CAS 登录原理：
> * 1.在用户进行登录时，会调用 django-cas 的登录函数
> * 2.函数会用 url 跳转去 CAS 服务器上进行用户信息验证，当验证成功时，会返回用户名
> * 3.django 会根据该用户名去自己的 auth_user 表中查找用户，若没有用户，则新创建。

再次登录:
> * 当用户再次登录，就不经过 CAS 了，还是按原 django 的验证中间件，通过 cookie+session 判断。

所以要实现 django 的 uuap 登录，要用到 django 本身的 auth 中间件，以及 django_cas 插件。

![process](https://github.com/meetbill/django-cas/blob/develop/images/cas_process.jpg)

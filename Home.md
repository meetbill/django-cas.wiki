
<!-- vim-markdown-toc GFM -->

* [1 使用](#1-使用)
    * [1.1 CAS 登录流程](#11-cas-登录流程)
    * [1.2 CAS 登出流程](#12-cas-登出流程)
* [2 Django-cas 流程](#2-django-cas-流程)

<!-- vim-markdown-toc -->
## 1 使用
CAS 登录原理：
> * 1. 在用户进行登录时，会调用 django-cas 的登录函数
> * 2. 函数会用 url 跳转去 CAS 服务器上进行用户信息验证，当验证成功时，会返回用户名
> * 3. django 会根据该用户名去自己的 auth_user 表中查找用户，若没有用户，则新创建。

再次登录：
> * 当用户再次登录，就不经过 CAS 了，还是按原 django 的验证中间件，通过 cookie+session 判断。

所以要实现 django 的 uuap 登录，要用到 django 本身的 auth 中间件，以及 django_cas 插件。

![process](https://github.com/meetbill/django-cas/blob/develop/images/cas_process.jpg)

### 1.1 CAS 登录流程
Step 1：浏览器向 CAS 客户端发起登陆请求，CAS 客户端生成“登陆 URL”, 并把浏览器重定向到该 URL 登陆 URL: https://${cas-server-host}:${cas-server-port}/cas-server/login?service=${client-service-url} 
> * cas-server-host: cas 认证服务器的域名 
> * cas-server-port: cas 认证服务器的端口 
> * client-service-url: 用于登陆成功后，浏览器重定向的 URL
```
在 djanog-cas 中，会先判断是否可以从 cookie 中拿到 ticket，拿不到的话，调用 cas.views.py 中 _login_url 函数
访问地址为:
urlparse.urljoin(settings.CAS_SERVER_URL, login_type) + '?' + urlencode(params)
```

Step 2: 浏览器向“登陆 URL”发起重定向请求，CAS 服务端创建会话，把 TGT（Ticket Granting Ticket）放入 cookie，并返回登陆页面
```
跳转到了登录页面
```
Step 3：用户输入用户名和密码，然后提交登陆表单。CAS 服务端通过登陆验证后，会生成一个 ST(service ticket, 简称 ticket), 然后把浏览器重定向到 ${client-service-url}?ticket=${service-ticket}

Step 4：浏览器重定向到 ${client-service-url}?ticket=${service-ticket}发起重定向请求

Step 5: CAS 客户端取出 ticket，生成“ticket 验证 URL”, 然后向"ticket 验证 URL"发起 http GET 请求 "ticket 验证 URL":　http://${cas-server-host}:${cas-server-port}/cas-server/serviceValidate?ticket=${service-ticket}&service=${client-service-url}
```
ticket = request.GET.get('ticket')
```

Step 6: 如果 CAS 服务器通过 ticket 的有效性检查，那么会返回类似如下格式的 XML 片段 <!-- lang: xml --> <cas:serviceResponse xmlns:cas='http://www.yale.edu/tp/cas'> cas:authenticationSuccess cas:userAAAA</cas:user> </cas:authenticationSuccess> </cas:serviceResponse>
```
有效性检查:django/contrib/auth/__init__.py authenticate 函数
对 “ticket 验证 URL” 进行验证
```
验证插件:
> * (1) django 自带验证
>   * `[backend:]<django.contrib.auth.backends.ModelBackend object at 0x7f498bad1110> > `
>   * `[backend_path]:django.contrib.auth.backends.ModelBackend`
> * (2) django-cas 验证
>   * `[backend:]<cas.backends.CASBackend object at 0x7f498bad1590>`
>   * `[backend_path]:cas.backends.CASBackend`
>     * CASBackend 中 authenticate 方法用于验证身份

验证时会获取 user 表 User = get_user_model()（class 'django.contrib.auth.models.User'），用于当用户验证通过后插入到表中

其中 AAAA 是登陆的用户名 否则返回： <!-- lang:xml --> <cas:serviceResponse xmlns:cas='http://www.yale.edu/tp/cas'> <cas:authenticationFailure code='XXX'> YYY </cas:authenticationFailure> </cas:serviceResponse>

其中：

XXX 的可能取值是 INVALID_TICKET, CREATION_ERROR, INVALID_SERVICE
YYY 是错误描述信息
至此 CAS 的登陆流程结束

登陆成功后，CAS 客户端应该在会话中保存登陆状态信息。CAS 服务器通常在 Step 6 会建立 ticket 和 ${client-service-url}的映射关系，以便在登出时通知其业务系统清除缓存中的状态信息

### TGT、ST、PGT、PT之间关系

> * 1）ST是TGT签发的。用户在CAS上认证成功后，CAS生成TGT，用TGT签发一个ST，ST的ticketGrantingTicket属性值是TGT对象，然后把ST的值redirect到客户应用。
> * 2）PGT是ST签发的。用户凭借ST去访问Proxy service，Proxy service去CAS验证ST（同时传递PgtUrl参数给CAS），如果ST验证成功，则CAS用ST签发一个PGT，PGT对象里的ticketGrantingTicket是签发ST的TGT对象。
> * 3）PT是PGT签发的。Proxy service代理back-end service去CAS获取PT的时候，CAS根据传来的pgt参数，获取到PGT对象，然后调用其grantServiceTicket方法，生成一个PT对象。
### 1.2 CAS 登出流程

浏览器或 CAS 客户端向“登出 URL”发起 GET 请求： "登出 URL"： https://${cas-server-host}:${cas-server-port}/cas-server/logout CAS 服务器销毁 TGT 和 ST，并向所有已登陆的业务系统发出登出通知请求


## 2 Django-cas 流程

pine/urls.py
```
from django.conf.urls import url,include
from django.contrib import admin
from django.contrib.auth.decorators import login_required

from django.views.generic import TemplateView
import cas.views

urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url(r'^api/', include('api.urls')),
    url(r'^accounts/login/$', cas.views.login, name='login'),
    url(r'^accounts/logout/$', cas.views.logout, name='logout'),
    url(r'^$', login_required(TemplateView.as_view(template_name='index.html'))),
]
```

django.contrib.auth.decorators::login_required

cas.views.login
```
login:: [Request]:<WSGIRequest: GET '/accounts/login/?next=/'>
login:: [next_page]:None
login:: [required]:False
login:: [gateway]:False

-----------------------------
此时 request.user 为 AnonymousUser 对象

from django.contrib.auth.models import AnonymousUser
class AnonymousUser:
    id = None
    pk = None
    username = ''
    is_staff = False
    is_active = False
    is_superuser = False
    _groups = EmptyManager(Group)
    _user_permissions = EmptyManager(Permission)
-----------------------------
django.contrib.auth.models.AnonymousUser是一个实现django.contrib.auth.models.User接口的类，具有以下差异：

id始终是None。
username 永远是空字符串。
get_username() 总是返回空字符串。
is_anonymous是True 不是False。
is_authenticated是 False不是True。
is_staff并且 is_superuser永远 False。
is_active永远False。
groups并且 user_permissions总是空的。
set_password()， check_password()， save()和 delete()提高NotImplementedError。


# 生成 CAS server 地址
service = _service_url(request, next_page, False)
```

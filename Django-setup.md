Welcome to the ChloroWeb wiki!

```script
django-admin startproject mysite .
python manage.py migrate
python manage.py startapp blog # 이후 mysite/setting.py INSTALLED_APP 에 blog 추가
# settings installed apps 에 blog 추가
```

```python
#mysite/urls.py 에 다음을 추가

url(r'^blog/', include('blog.urls'))
path('kkd2/',include('kkd2.urls'))

#blog/urls.py 에 다음을 추가

from django.conf.urls import url
from . import views
urlpatterns = [
    url(r'^$', views.post_list, name='post_list'),
    
]
# blog/templates/blog 에 post_list.html 생성
```

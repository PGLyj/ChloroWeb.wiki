Welcome to the ChloroWeb wiki!

```script
django-admin startproject mysite . # django project 시작하기
# manage.py 사이트 관리를 도와줌, 웹서버 시작을 가능하게 함
python manage.py migrate
python manage.py startapp blog # 이후 mysite/setting.py INSTALLED_APP 에 blog 추가
# settings installed apps 에 blog 추가
```
```python
# 정적파일 경로 추가
STATIC_URL = '/static/'
STATIC_ROOT = os.path.join(BASE_DIR, 'static')

# mysite/settings.py sqlite3

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
    }
}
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

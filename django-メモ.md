# django メモ

## プロジェクト、アプリの作成

```bash
$ django-admin startproject <project name> .  
$ python3 manage.py startapp <app name>
```

### アプリの登録

<project name>/settings.py のINSTALLED_APPS/LANGUAGE_CODE/TIME_ZONEをそれぞれ編集

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    '<app name>.apps.<App name>Config' # 追加
]
```
※startappでAppConfigを継承したAppnameConfigクラスが生成されるから apps. のあとは先頭大文字

### adminユーザの作成

```bash
$ python3 manage.py createsuperuser
```

### 管理画面にアプリを紐づけする

/app name/admin.py

```python
from django.contrib import admin
from .models import <AppClass>

# Register your models here.
admin.site.register(<AppClass>)
```

## 開発

### モデルの記述

todoアプリのモデル記述例

```python3
from django.db import models

# Create your models here.
class Todo(models.Model):
    title = models.CharField("タスク名", max_length=30)
    description = models.TextField("詳細", blank=True)
    deadline = models.DateField("締切")

    def __str__(self):
        return self.title
```

### マイグレーション

```bash
$python3 manage.py migrate 
$python3 manage.py makemigrations <app name>
```


djangoの基本的なアプリ開発は

1. /app name/views.py でコントローラーを作成し、　　
2. /app name/urls.pyでURLを紐づけて　　
3. /app name/templates/app name/ 以下にテンプレートファイルを作成する

という流れ


## 参考URL

* https://docs.djangoproject.com/ja/4.1/intro/tutorial01/
* https://tech-diary.net/django-todo-tutorial/#index_id0

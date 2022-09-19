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

## 開発

### マイグレーション

```bash
$python3 manage.py migrate 
$python3 manage.py makemigrations <app name>
```


# django メモ

## プロジェクト、アプリの作成

```bash
$ django-admin startproject <project name> .  
$ python3 manage.py startapp <app name>
```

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


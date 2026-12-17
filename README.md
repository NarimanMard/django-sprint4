# Блогикум. Часть 2

Публикации, категории и места хранятся в SQLite. Главная показывает пять свежих доступных публикаций. Управление контентом доступно в панели администратора.

Из папки с `requirements.txt` выполните в PowerShell.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe blogicum/manage.py migrate
.\.venv\Scripts\python.exe blogicum/manage.py createsuperuser
.\.venv\Scripts\python.exe blogicum/manage.py runserver
```

Откройте http://127.0.0.1:8000/. Чтобы добавить свои публикации, войдите на http://127.0.0.1:8000/admin/. Для тестов запустите `.\.venv\Scripts\python.exe -m pytest`.

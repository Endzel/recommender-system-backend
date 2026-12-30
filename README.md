# recommender-system-backend
Back-end para una sistema de aplicación web dirigido a establecer recomendaciones turísticas a grupos.

Se requiere MySQL Server 8.4 o superior, la versión mínima compatible con Django 6.1.

Crear los archivos de migración después de realizar cambios en los modelos:
- python manage.py makemigrations

Aplicar los cambios del esquema en la base de datos:
- python manage.py migrate

Iniciar servidor:
- python manage.py runserver

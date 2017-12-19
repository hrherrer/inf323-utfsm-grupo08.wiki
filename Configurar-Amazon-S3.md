# Instalación
Antes de configurar Amazon S3, es necesario instalar lo siguiente:
```
pip install boto3
pip install django-storages
```

# Configuración
Se debe Modificar el archivo `settings.py`. En primer lugar se debe agregar `storages` a **INSTALLED_APPS**, quedando similar a lo siguiente:
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'storages',
]
```

Finalmente, agregar la siguiente configuración, reemplazando los valores existentes que correspondan:
```
AWS_ACCESS_KEY_ID = '<access_key>'
AWS_SECRET_ACCESS_KEY = '<secret_access_key>'
AWS_STORAGE_BUCKET_NAME = 'grupo08.mosorio.me'
AWS_S3_CUSTOM_DOMAIN = '%s.s3.amazonaws.com' % AWS_STORAGE_BUCKET_NAME
AWS_S3_OBJECT_PARAMETERS = {
    'CacheControl': 'max-age=86400',
}
AWS_LOCATION = 'static'

STATICFILES_DIRS = [
    os.path.join(BASE_DIR, 'static'),
]

STATIC_URL = 'https://%s/%s/' % (AWS_S3_CUSTOM_DOMAIN, AWS_LOCATION)
STATICFILES_STORAGE = 'storages.backends.s3boto3.S3Boto3Storage'

AWS_S3_SECURE_URLS = False
```

# Carga de archivos estáticos
Se debe crear el directorio `static` en la raíz el proyecto y luego copiar los archivos que se deseen usar. Finalmente, usar el siguiente comando para sincronizar los archivos:
```
python manage.py collectstatic
```
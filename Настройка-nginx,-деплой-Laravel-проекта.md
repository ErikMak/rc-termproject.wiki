# Деплой Laravel 
Перейдите в папку с бэкендом проекта `recarBackend`. Выполняйте поэтапно следующие шаги:
## 1. Копирование конфигурации
```bash
> sudo cp .env.example .env
```
## 2. Настройка конфигурации
Установите пароль для пользователя базы данных DB_PASSWORD, все остальные поля будут заполнены по умолчанию.
## 3. Установите PHP зависимости
```bash
> sudo composer install
```
## 4. Сгенерируйте ключ
```bash
> sudo php artisan key:generate
```
## 5. Запустите миграции
```bash
> sudo php artisan migrate --seed
```
## 6. Создайте роли
```bash
> sudo php artisan permission:create-role user
> sudo php artisan permission:create-role admin
```
## 7. Сгенерировать ключ JWT
```bash
> sudo php artisan jwt:secret
```
# Маршрутизация nginx
## 1. Настройка конфигурации
Перейдите в директорию `/etc/nginx/sites-available` и откройте конфиг `default`
```bash
> nano default
```
Скопируйте следующий код:
```                                     
server {                               
        listen 80 default_server;      
        listen [::]:80 default_server; 
        root /var/www/rc-termproject/recarBackend/public;

        index index.php;

        server_name _;

        location / {
                try_files $uri $uri/ /index.php$is_args$args;
        }
        location /dtp-prediction/ {
                proxy_pass http://127.0.0.1:8000/;
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;
        }

        location ~ \.php$ {
                fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
                fastcgi_index index.php;
                fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
                include fastcgi_params;
                fastcgi_hide_header X-powered-By;
        }
        location ~ /\.(?!well-known).* {
                deny all;
        }
}
```
Перезагрузите nginx
```bash
> sudo systemctl reload nginx
```
# Выдача прав
Ввести следующие команды, если при открытии сайта возникает ошибка Permission Denied
```bash
> sudo chown -R root:www-data -R /var/www/rc-termproject
> sudo chmod -R 777 /var/www/rc-termproject
> php artisan cache:clear
> sudo composer dump-autoload
```

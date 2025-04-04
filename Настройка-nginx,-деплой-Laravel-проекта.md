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
# Выдача прав
Ввести следующие команды, если при открытии сайта возникает ошибка Permission Denied
```bash
> sudo chown -R root:www-data -R /var/www/rc-termproject
> sudo chmod -R 777 /var/www/rc-termproject
> php artisan cache:clear
> sudo composer dump-autoload
```

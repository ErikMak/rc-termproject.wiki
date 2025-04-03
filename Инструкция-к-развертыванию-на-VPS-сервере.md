# Аренда сервера
Предварительно необходимо арендовать VPS сервер с операционной системой Ubuntu не ниже версии 22.04 с публичным IP адресом для доступа по SSH. Подключитесь к серверу по SSH и приступайте к настройке и развертыванию веб-приложения.
# Создание пользователя
## 1. Создание пользователя rcadmin
```bash
> sudo adduser rcadmin
Enter new UNIX password:
Retype new UNIX password:
passwd: password updated successfully
```
Введите пароль для пользователя, остальные поля оставьте пустыми нажатием ENTER
```bash
Changing the user information for 8host
Enter the new value, or press ENTER for the default
Full Name []:
Room Number []:
Work Phone []:
Home Phone []:
Other []:
Is the information correct? [Y/n]
```
## 2. Добавление пользователя в группу sudo
```bash
> sudo usermod -aG sudo rcadmin
```
## 3. Проверка
```bash
> su - rcadmin
> sudo ls -la /root
```
# Установка зависимостей
Поэтапно следуйте инструкции, вводя необходимые команды.
## 1. Обновление дистрибутивов на базе Ubuntu
```bash
> sudo apt update
```
## 2. Установка nginx
```bash
> sudo apt install nginx
> sudo systemctl reload nginx
```
## 3. Установка PostgreSQL
```bash
> sudo apt install postgresql
> sudo apt-get intall postgresql-contrib
> sudo -u postgres psql
```
Смена пароля для postgres
```sql
\password
Enter new password for user "postgres":
\q
```
```bash
> sudo systemctl reload postgresql
```
## 4. Установка PHP-FPM-8.2
```bash
> sudo apt update && sudo apt install -y software-properties-common 
> sudo add-apt-repository ppa:ondrej/php 
> sudo apt update
> sudo apt install php8.2-fpm
```
## 5. Установка Git
```bash
> sudo apt install git
```
## 6. Установка composer
```bash
> sudo apt install php-cli unzip
```
Введите команды, проверьте отображение хэша
```bash
> cd ~
> curl -sS https://getcomposer.org/installer -o /tmp/composer-setup.php
> HASH=`curl -sS https://composer.github.io/installer.sig`
> echo $HASH
```
Выполните в одну строку команду, проверьте вывод сообщения "Installer verified"
```bash
> php -r "if (hash_file('SHA384', '/tmp/composer-setup.php') === '$HASH') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
```
```bash
> sudo php /tmp/composer-setup.php --install-dir=/usr/local/bin --filename=composer
```
Проверьте работу composer командой
```bash
> composer
```
## 7. Установка NODE NPM
```bash
> sudo apt-get update
> sudo apt-get install -y ca-certificates curl gnupg
> sudo mkdir -p /etc/apt/keyrings
> curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg
> NODE_MAJOR=20
> echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_$NODE_MAJOR.x nodistro main" | sudo tee /etc/apt/sources.list.d/nodesource.list
```
```bash
> sudo apt-get update
> sudo apt-get install nodejs -y
```
## 8. Установка пакетов PHP Extensions
```bash
> sudo apt-get install -y php-common php-mysql php-zip php-gd php-mbstring php-curl php-xml php-bcmath php-pgsql php8.2-pgsql
```
В окне с предложением рестарта нажать ENTER
## 9. Активировать пакеты в конфиге php.ini
Перейти в директорию `/etc/php/8.2/fpm` и открыть конфиг `php.ini`. Раскомментировать необходимые пакеты.
## 10. Создание БД и пользователя БД
```bash
> sudo su postgres
> createuser -P --interactive 
Enter name of role to add: rcadmin
Enter password for new role:
Enter it again:
Shall the new role be a superuser? (y/n) y
```
```bash
> su rcadmin
> createdb
> createdb recar_db
```
Проверка подключения к базе данных
```bash
> sudo psql -U rcadmin -h localhost -w -d recar_db --password
\conninfo
You are connected to database "recar_db" as user "rcadmin" on host "localhost" (address "127.0.0.1") at port "5432".
SSL connection (protocol: TLSv1.3, cipher: TLS_AES_256_GCM_SHA384, bits: 256, compression: off)
```
# Клонирование проекта
Необходимо перейти в директорию `/var/www/html` и выполнить команду 
```bash
> sudo git clone https://github.com/ErikMak/rc-termproject.git
```
После клонирования репозитория можно перейти к настройке маршрутизации nginx и laravel.



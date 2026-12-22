# Используем официальный образ PHP с Apache
FROM php:8.2-apache
# Устанавливаем дополнительные расширения PHP
RUN docker-php-ext-install pdo_mysql mysqli
# Копируем исходный код приложения
COPY src/ /var/www/html/
# Устанавливаем рабочую директорию
WORKDIR /var/www/html
# Указываем порт контейнера
EXPOSE 80
# Apache запускается автоматически
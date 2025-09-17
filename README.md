    PZ1 Технологии индустриального программирования.
    Студент: Выборнов О.А.
    Группа: ЭФМО-02-25
    
Как запустить:

1)склонировать репозиторий:

    git clone -b main --single-branch https://github.com/omnikk/PZ1.git

2.1)Через .exe файл

2.2)Через cmd командой "go run ./cmd/server"

Проверка Go и Git (go version, git --version);
Минимальный сервер на порту 8080;
Запуск go run ./cmd/server;
curl /hello : Hello, world!;
curl /user : JSON с UUID;
Сервер на кастомном порту 8081;
Установка переменной окружения $env:APP_PORT="8081";
Запуск go run ./cmd/server;
curl /hello : Hello, world!;
curl /user : JSON с UUID;
curl /health : JSON с "status":"ok" и текущим временем RFC3339

![Гифка с Gifius ru (1)](https://github.com/user-attachments/assets/d4bcb392-e020-4a88-b120-6009c1b1a455)

Пример запроса:

<img width="867" height="431" alt="image" src="https://github.com/user-attachments/assets/dc092d9d-fb87-4b0b-9b3d-86a7f47e0490" />


Cтруктура проекта:

    helloapi/
      cmd/
        server/
        main.go
    go.mod
    go.sum
    README.md
    
Описание структуры:

    cmd/server - Основное приложение
    go.mod - Файл модуля Go с зависимостями
    go.sum - Файл версий зависимостей проекта



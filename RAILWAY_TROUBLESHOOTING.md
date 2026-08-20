# Railway Troubleshooting

## Если развертывание не удается:

### 1. Проверьте логи в Railway
- Перейдите в ваш проект на Railway
- Откройте вкладку "Logs"
- Ищите ошибки в выводе

### 2. Общие проблемы и решения:

#### Ошибка: "BOT_TOKEN не найден"
- **Решение:** Добавьте переменную `BOT_TOKEN` в Railway Variables
- Значение: `8698162019:AAELC80MxKfXeFDUO02pN_ryXGXTBdGYxhY`

#### Ошибка: "python3: command not found"
- **Решение:** Должно быть исправлено с Dockerfile

#### Ошибка: "Module not found"
- **Решение:** Проверьте requirements.txt

#### Ошибка: "File not found"
- **Решение:** Убедитесь, что index.html находится в корне проекта

### 3. Обязательные переменные окружения в Railway:
```
BOT_TOKEN=8698162019:AAELC80MxKfXeFDUO02pN_ryXGXTBdGYxhY
PORT=5000
WEB_APP_URL=https://ваш-приложение.railway.app
```

### 4. Проверьте структуру файлов:
```
telegram-bot-roulette/
├── bot.py
├── index.html
├── requirements.txt
├── Dockerfile
├── railway.json
├── Procfile
└── .gitignore
```

### 5. Если все еще не работает:
1. Удалите проект на Railway
2. Проверьте, что все файлы загружены на GitHub
3. Создайте новый проект на Railway
4. Добавьте переменные окружения
5. Попробуйте redeploy

### 6. Локальное тестирование:
```bash
# Установите зависимости
pip install -r requirements.txt

# Запустите локально
python bot.py
```

Если локально работает, но на Railway нет - проблема в конфигурации Railway.

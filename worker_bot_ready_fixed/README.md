# Worker Bot PRO Fixed

## Запуск Windows PowerShell

```powershell
cd Desktop\worker_bot_pro_fixed
python -m pip install -r requirements.txt
Copy-Item .env.example .env
notepad .env
python main.py
```

В `.env`:
```env
BOT_TOKEN=токен_от_BotFather
MAIN_ADMIN_ID=твой_telegram_id
TZ=Europe/Kyiv
```

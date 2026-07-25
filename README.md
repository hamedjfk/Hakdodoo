# ربات فیلم VIP — نسخه Render با main.py

## امنیت ضروری
توکن قبلی که در چت فرستاده شده را در **@BotFather** فوراً Revoke کنید. توکن تازه را در Render، در Environment Variables وارد کنید؛ آن را داخل کد یا Git/ZIP نگذارید.

## استقرار در Render
1. یک **Web Service** جدید بسازید و این پروژه را از GitHub یا ZIP آپلود کنید.
2. تنظیمات:
   - Runtime: `Python 3`
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `python main.py`
3. در بخش Environment Variables این‌ها را اضافه کنید:
   - `BOT_TOKEN` = توکن تازه BotFather
   - `OWNER_ID` = `1232259973`
   - `DATA_DIR` = `/var/data`
4. اگر پلن شما Persistent Disk دارد، یک Disk با Mount Path دقیقاً `/var/data` اضافه کنید. این کار برای ماندگاری `config.json` بعد از Deploy/Restart مهم است.
5. بعد از Deploy، آدرس `https://YOUR-SERVICE.onrender.com/health` باید پاسخ `{"status":"ok",...}` بدهد. همین آدرس برای Health Check یا Ping است.

## درباره Ping
Ping فقط برای Web Service آدرس‌دار ممکن است. سرویس رایگان Render ممکن است با وجود Ping هم محدودیت/خواب یا تأخیر داشته باشد؛ برای اجرای قابل‌اتکا از سرویس همیشه‌روشن و Persistent Disk استفاده کنید.

## تنظیم تلگرام
- در BotFather، Group Privacy را خاموش کنید.
- ربات را در گروه عمومی ادمین با مجوز حذف پیام کنید.
- ربات را در VIP ادمین با مجوز تأیید درخواست عضویت کنید.
- لینک VIP باید Request Admin Approval باشد.
- در پی‌وی ربات `/start` بزنید تا بکاپ‌ها به شما برسند.

## فرمان‌ها — فقط مالک
در گروه عمومی: `/setup public`

در VIP: `/setup vip https://t.me/+YOUR_JOIN_REQUEST_LINK`

تغییر حد نصاب: `/setcount 10`

بکاپ فوری: `/backup`

ریستور: فایل JSON بکاپ را در پی‌وی ربات بفرستید و کپشن آن را `/restore` بگذارید.

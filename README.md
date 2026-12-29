# Publico Coffee Telegram Mini App

Static HTML Telegram Mini App prototype hosted on GitHub Pages. It contains ten illustrated micro-lessons, quizzes, local XP/progress, a document category index, and a calendar interface ready to connect to the shared API. Replace the API origin in `index.html` when the backend has an HTTPS address. Telegram identity used for the greeting is cosmetic; the backend verifies `initData` before serving private data and team events.


## Программа стажёра и ТТК

Раздел «Стажёрам» содержит программу дней 0–10 из файла «Обучение и грейды.xlsx», чек-листы, поля для заметок по аттестации и редактируемую таблицу. Раздел «Справочник» содержит развёрнутые материалы по предоставленным PDF и листы ТТК из «ТТК Паблико.xlsx». Изменения в таблицах и чек-листах сохраняются в localStorage браузера; они не синхронизируются между устройствами и не изменяют исходные файлы.

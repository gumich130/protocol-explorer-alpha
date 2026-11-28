# **SMTP**



**SMTP** переносит почту: из вашего почтового приложения на сервер провайдера, а с этого сервера на сервер получателя. 

Это разговор короткими текстовыми командами, на каждую из которых приходит трёхзначный код ответа. 

Чтение почты — другая задача, её решают IMAP или POP3.



**Ключевые параметры:**

* Уровень: прикладной (L7)
* Порты: 465/587 отправка, 25 пересылка
* Транспортный: TCP, обычно с TLS
* Команды: EHLO, MAIL, RCPT, DATA
* Ответы: 2xx ок, 3xx продолжайте, 4/5xx ошибка
* Описан в: RFC 5321, RFC 6409











**По шагам:**



*1. Защищённое подключение — порт 465, TLS с самого начала.*

Alice нажимает «Отправить». Её почтовое приложение подключается к серверу отправки провайдера smtp.example.com на порт 465. На этом порту TLS начинается сразу, поэтому весь разговор SMTP, включая её пароль, зашифрован.

*Параметры:* сервер smtp.example.com:465; безопасность — TLS с самого начала; затем SMTP внутри TLS.

*Пакеты:* SYN, клиент → smtp.example.com, 66 B; SYN‑ACK, smtp.example.com → клиент, 66 B; ACK, клиент → smtp.example.com, 60 B; Client Hello, клиент → smtp.example.com, TLSv1.3, 571 B; Server Hello, smtp.example.com → клиент, TLSv1.3, 2.9 KB; Finished, клиент → smtp.example.com, TLSv1.3, 118 B.



2. *Приветствие и вход — EHLO, затем AUTH.*

Сервер приветствует кодом 220. Приложение говорит EHLO, а сервер перечисляет, что поддерживает, включая AUTH. Приложение входит через AUTH PLAIN (имя пользователя и пароль в base64) и получает 235: вход выполнен.

*Параметры:* приветствие — 220 … ESMTP; возможности — AUTH, PIPELINING, SIZE …; результат входа — 235 2.7.0.

*Пакеты:* 220, smtp.example.com → клиент, 220 smtp.example.com ESMTP, 112 B, зашифрован; EHLO, клиент → smtp.example.com, EHLO alice-laptop, 95 B, зашифрован; 250, smtp.example.com → клиент, 250-PIPELINING, 250-AUTH PLAIN LOGIN …, 208 B, зашифрован; AUTH, клиент → smtp.example.com, AUTH PLAIN AGFsaWNlAHNl…, пользователь и пароль base64, 109 B, зашифрован; 235, smtp.example.com → клиент, 235 2.7.0 Authentication successful, 113 B, зашифрован.



3. *Отправка письма — конверт, затем содержимое.*

MAIL FROM и RCPT TO — это конверт: отправитель и получатель. PIPELINING позволяет уместить все три команды в одном пакете. После 354 идёт само письмо, которое заканчивается строкой из одной точки.

*Параметры:* конверт — alice@example.com → bob@example.org; конец содержимого — строка из одной .; результат — 250 Ok: queued.

*Пакеты:* MAIL · RCPT · DATA, клиент → smtp.example.com, MAIL FROM:[alice@example.com](mailto:alice@example.com), RCPT TO:[bob@example.org](mailto:bob@example.org), DATA, 140 B, зашифрован; 250 · 250 · 354, smtp.example.com → клиент, 250 2.1.0 Ok, 250 2.1.5 Ok, 354 End data with <CR><LF>.<CR><LF>, 141 B, зашифрован; Письмо, клиент → smtp.example.com, Subject: Lunch on Friday?, … письмо …, ., 395 B, зашифрован; 250 В очереди, smtp.example.com → клиент, 250 2.0.0 Ok: queued as 4A1F2C3D9E, 112 B, зашифрован.



4. *Поиск сервера Bob — запрос MX в DNS.*

Теперь провайдер Alice должен доставить письмо в example.org. Он запрашивает в DNS запись MX этого домена, где указан сервер, принимающий его почту, а затем ищет адрес этого сервера.

*Параметры:* запись MX — 10 mx.example.org; адрес — A 198.51.100.25; спрашивает провайдер Alice.

*Пакеты:* DNS‑запрос, smtp.example.com → DNS‑резолвер, MX? example.org, 82 B; DNS‑ответ, DNS‑резолвер → smtp.example.com, example.org MX 10 mx.example.org, 101 B; DNS‑запрос, smtp.example.com → DNS‑резолвер, A? mx.example.org, 85 B; DNS‑ответ, DNS‑резолвер → smtp.example.com, mx.example.org A 198.51.100.25, 101 B.



5. *Сервер — серверу — порт 25, переход на TLS через STARTTLS.*

Провайдер подключается к mx.example.org на порт 25. Этот разговор начинается открытым текстом: приветствие и ответ на EHLO объявляют STARTTLS, провайдер запрашивает его, получает 220, и обе стороны переходят на TLS.

*Параметры:* сервер mx.example.org:25; начинается как открытый текст; переход на TLS — STARTTLS → 220 → TLS.

*Пакеты:* SYN, smtp.example.com → mx.example.org, 74 B; SYN‑ACK, mx.example.org → smtp.example.com, 74 B; ACK, smtp.example.com → mx.example.org, 66 B; 220, mx.example.org → smtp.example.com, 220 mx.example.org ESMTP, 100 B; EHLO, smtp.example.com → mx.example.org, EHLO smtp.example.com, 89 B; 250, mx.example.org → smtp.example.com, 250-PIPELINING, 250-STARTTLS …, 188 B; STARTTLS, smtp.example.com → mx.example.org, STARTTLS, 76 B; 220, mx.example.org → smtp.example.com, 220 2.0.0 Ready to start TLS, 96 B; Client Hello, smtp.example.com → mx.example.org, TLSv1.3, 583 B; Server Hello, mx.example.org → smtp.example.com, TLSv1.3, 2.9 KB; Finished, smtp.example.com → mx.example.org, TLSv1.3, 130 B.



6. *Доставка — та же транзакция ещё раз.*

Уже с TLS провайдер повторяет EHLO, затем конверт и письмо, теперь с добавленной подписью DKIM и заголовком Received. Сервер Bob проверяет SPF, DKIM и DMARC и принимает его.

*Параметры:* EHLO, клиент → mx.example.org, EHLO smtp.example.com, 111 B, зашифрован; нужен вход — нет (сервер — серверу); сообщение — 1316 байт (подписано); результат — 250 Ok: queued.

*Пакеты:* 250, mx.example.org → smtp.example.com, 250-PIPELINING, 250-SIZE …, 196 B, зашифрован; MAIL · RCPT · DATA, smtp.example.com → mx.example.org, MAIL FROM:[alice@example.com](mailto:alice@example.com), RCPT TO:[bob@example.org](mailto:bob@example.org), DATA, 162 B, зашифрован; 250 · 250 · 354, mx.example.org → smtp.example.com, 250 2.1.0 Ok, 250 2.1.5 Ok, 354 End data with <CR><LF>.<CR><LF>, 153 B, зашифрован; Письмо, smtp.example.com → mx.example.org, DKIM-Signature: …, … письмо …, ., 1407 B, зашифрован; 250 В очереди, mx.example.org → smtp.example.com, 250 2.0.0 Ok: queued as 7B3E9F01A2, 124 B, зашифрован.







*Итог:* приложение Alice передало письмо её провайдеру по зашифрованному соединению со входом в аккаунт. Провайдер нашёл почтовый сервер Bob в DNS и переслал письмо туда, переведя это соединение на TLS. Теперь оно ждёт в ящике Bob, пока тот не прочтёт его через IMAP или POP3. Узлы — ноутбук → провайдер → Bob; отправка — порт 465, TLS, вход; пересылка — порт 25, STARTTLS; проверки у Bob — SPF, DKIM, DMARC.


# nextcloud-mail-stack

Ansible-плейбук для развёртывания **Nextcloud** вместе с почтовым стеком: **Postfix** (SMTP + SASL + DKIM), **Dovecot** (IMAP/LMTP + TLS), **ClamAV/Amavis** (антивирус) и приложением **Nextcloud Mail**.

> ⚠️ Значения в репозитории обезличены: домен — `mail.example.com`, IP — `192.0.2.10`, пароли — плейсхолдеры `CHANGE_ME_*`. Перед запуском их нужно заменить своими (см. [Что отредактировать](#1-что-отредактировать)).

---

## Структура проекта

```
site.yml                 # точка входа: подключает все роли
inventory.ini            # хост(ы), на которые ставим
ansible.cfg              # настройки ansible (sudo, host key checking)
group_vars/all.yml       # ВСЕ переменные: домен, пароли, порты, список ящиков
roles/
  common/          # iptables, fail2ban, certbot (Let's Encrypt)
  postfix/         # SMTP, SASL, OpenDKIM
  dovecot/         # IMAP, LMTP, TLS
  clamav/          # ClamAV + Amavis (антивирусная фильтрация почты)
  nextcloud/       # Nextcloud, Nginx, MariaDB, Redis
  nextcloud-mail/  # установка приложения Mail и автонастройка ящиков
```

---

# Установка

## 1. Что отредактировать

### `group_vars/all.yml` — основной файл с настройками

| Переменная | Что поставить |
|---|---|
| `domain` | ваш реальный домен почтового сервера (например, `mail.mydomain.ru`) |
| `nextcloud_domain` | домен Nextcloud (может совпадать с `domain`) |
| `postfix_hostname`, `postfix_mailname` | обычно то же, что `domain` |
| `nextcloud_admin_password` | надёжный пароль администратора Nextcloud |
| `nextcloud_db_password` | надёжный пароль БД |
| `mail_users[*].password` | пароли почтовых ящиков (по одному на каждого пользователя) |

Все значения с `CHANGE_ME_...` обязательно заменить — иначе вы развернёте сервер с предсказуемыми паролями.

`letsencrypt_email` подставляется автоматически как `admin@<ваш домен>` — отдельно править не нужно. Список ящиков задаётся в `mail_users` — добавляйте/удаляйте записи по нужному числу пользователей.

> Хранить пароли открытым текстом плохо. Лучше зашифровать файл переменных: `ansible-vault encrypt group_vars/all.yml`, а плейбук запускать с `--ask-vault-pass`.

### `inventory.ini` — куда ставим

Замените `192.0.2.10` на реальный IP-адрес (или DNS-имя) вашего сервера. Адрес `192.0.2.10` зарезервирован для документации (RFC 5737) и никуда не ведёт — без правки плейбук не подключится.

```ini
[nextcloud_server]
nextcloud ansible_host=ВАШ_IP ansible_user=root ansible_become=true
```

## 2. Запуск

```bash
# Полное развёртывание
ansible-playbook -i inventory.ini site.yml

# Только одна роль (по тегам)
ansible-playbook -i inventory.ini site.yml --tags postfix
ansible-playbook -i inventory.ini site.yml --tags dovecot
ansible-playbook -i inventory.ini site.yml --tags nextcloud
ansible-playbook -i inventory.ini site.yml --tags nextcloud-mail

# Прогон без изменений (dry-run)
ansible-playbook -i inventory.ini site.yml --check
```

## 3. Необходимые DNS-записи

Замените `example.com` на свой домен и подставьте реальные IP.

| Тип  | Имя              | Значение                                              |
|------|------------------|-------------------------------------------------------|
| A    | mail             | IP почтового сервера                                  |
| A    | cloud            | IP сервера Nextcloud                                  |
| MX   | @                | mail.example.com, приоритет 10                        |
| TXT  | @                | `v=spf1 mx ~all`                                      |
| TXT  | mail._domainkey  | публичный ключ DKIM                                   |
| TXT  | _dmarc           | `v=DMARC1; p=quarantine; rua=mailto:admin@example.com`|

Публичный ключ DKIM генерируется при развёртывании. Получить его и записать в TXT-запись `mail._domainkey`:

```bash
cat /etc/opendkim/keys/<ваш домен>/mail.txt
```

## 4. ⚠️ ClamAV: антивирусные базы не скачиваются из России

Роль `clamav` при развёртывании пытается скачать антивирусные базы командой `freshclam`. **Из России это, как правило, не работает без обхода блокировок.**

Причина: официальное зеркало баз `database.clamav.net` раздаётся через CDN Cloudflare, доступ к которому из РФ нестабилен и часто блокируется/режется. В результате `freshclam` не может скачать файлы баз (`main.cvd`, `daily.cvd`, `bytecode.cvd`) и завершается с таймаутом.

У задачи загрузки баз стоит `failed_when: false`, поэтому **развёртывание не упадёт** — но базы просто не загрузятся, и антивирус будет работать без актуальных сигнатур. Их нужно получить отдельно одним из способов:

**Вариант A — прокси/VPN для freshclam.** Пропишите прокси в `/etc/clamav/freshclam.conf`:

```conf
HTTPProxyServer 127.0.0.1
HTTPProxyPort   3128
```

Затем `sudo freshclam` и `sudo systemctl restart clamav-freshclam clamav-daemon`.

**Вариант B — альтернативное зеркало.** Если есть доступное из РФ зеркало баз, укажите его в `freshclam.conf`:

```conf
DatabaseMirror ваше-зеркало.example
```

**Вариант C — ручная загрузка.** Скачайте `.cvd`-файлы на машине с доступом (например, через VPN) и скопируйте их в `/var/lib/clamav/`, после чего перезапустите `clamav-daemon`. Для поддержания локального зеркала удобна утилита `cvdupdate`.

> Пока базы не загружены, антивирусная проверка почты бесполезна — обязательно доведите этот шаг до конца.

## 5. ⚠️ Greylisting нужно настраивать вручную

Серый список (greylisting) в плейбуке **не настраивается** — его добавляют руками после развёртывания. Обычно через `postgrey`:

```bash
sudo apt install postgrey
```

Затем в `/etc/postfix/main.cf` в блок `smtpd_recipient_restrictions` добавьте `check_policy_service` **после** `reject_unauth_destination` (важно, чтобы серому списку отдавалась только прошедшая базовые проверки почта):

```conf
smtpd_recipient_restrictions =
    permit_mynetworks,
    permit_sasl_authenticated,
    reject_non_fqdn_recipient,
    reject_unknown_recipient_domain,
    reject_unauth_destination,
    check_policy_service inet:127.0.0.1:10023
```

`10023` — порт postgrey по умолчанию в Debian/Ubuntu. Применить:

```bash
sudo systemctl enable --now postgrey
sudo systemctl reload postfix
```

> Greylisting заметно режет спам, но первое письмо от нового отправителя задерживается на несколько минут — это нормальное поведение серого списка.

## 6. Проверка после установки

```bash
postfix check
doveadm auth test user@example.com password
sudo -u www-data php /var/www/nextcloud/occ status
sudo -u www-data php /var/www/nextcloud/occ app:list
ls -lh /var/lib/clamav/            # базы ClamAV на месте?
```

---

# Использование

Повседневное обслуживание работающего сервера. Все команды ниже выполняются на самом сервере от `root` (или через `sudo`).

## Управление пользователями: `mailctl`

Плейбук ставит на сервер скрипт `mailctl` — он управляет пользователем сразу в двух местах: создаёт/удаляет почтовый ящик (Postfix + Dovecot) **и** учётку в Nextcloud, чтобы приложение Mail подхватило её автоматически.

```
mailctl create <имя> <пароль> [квота]   # создать пользователя (почта + Nextcloud)
mailctl passwd <имя> <новый_пароль>      # сменить пароль
mailctl delete <имя> [--purge]           # удалить пользователя
mailctl list                             # список всех пользователей
```

Имя пользователя — это часть до `@`; домен подставляется автоматически.

**Создать пользователя** с квотой 2 ГБ (если квоту не указать — 1 ГБ):

```bash
mailctl create ivan SuperSecret123 2G
```

Заведёт ящик `ivan@<домен>`, создаст Maildir, перезагрузит Postfix/Dovecot и создаст пользователя `ivan` в Nextcloud с тем же паролем.

**Сменить пароль** (меняется и в Dovecot, и в Nextcloud):

```bash
mailctl passwd ivan NovyParol456
```

**Удалить пользователя:**

```bash
mailctl delete ivan            # удаляет учётки, но ОСТАВЛЯЕТ письма на диске
mailctl delete ivan --purge    # удаляет вместе с письмами (Maildir)
```

Без `--purge` каталог с письмами остаётся в `/var/mail/vhosts/<домен>/<имя>` — на случай ошибки.

**Список пользователей** (отдельно почта и Nextcloud):

```bash
mailctl list
```

> Добавлять пользователей можно и через плейбук — впишите их в `mail_users` и прогоните `ansible-playbook -i inventory.ini site.yml --tags nextcloud-mail`. Но для разовых операций на живом сервере `mailctl` быстрее.

## Управление сервисами

```bash
# Статус
systemctl status postfix dovecot clamav-daemon amavis nginx php8.2-fpm mariadb

# Перезапуск
systemctl restart postfix
systemctl reload dovecot          # reload мягче restart — без обрыва сессий
systemctl restart clamav-daemon amavis
```

После ручной правки конфигов Postfix всегда проверяйте синтаксис до перезапуска: `postfix check`.

## Где что лежит

| Что | Путь |
|---|---|
| Письма пользователей | `/var/mail/vhosts/<домен>/<имя>/Maildir` |
| Пользователи Dovecot | `/etc/dovecot/users` |
| Ящики Postfix | `/etc/postfix/virtual_mailboxes` |
| Конфиг Postfix | `/etc/postfix/main.cf`, `/etc/postfix/master.cf` |
| Политика Amavis | `/etc/amavis/conf.d/50-user` |
| Базы ClamAV | `/var/lib/clamav/` |
| Ключи DKIM | `/etc/opendkim/keys/<домен>/` |
| Webroot Nextcloud | `/var/www/nextcloud` |
| TLS-сертификаты | `/etc/letsencrypt/live/<домен>/` |

## Команды Nextcloud (occ)

`occ` всегда запускается от `www-data`:

```bash
sudo -u www-data php /var/www/nextcloud/occ status
sudo -u www-data php /var/www/nextcloud/occ user:list

# Режим обслуживания (например, перед бэкапом)
sudo -u www-data php /var/www/nextcloud/occ maintenance:mode --on
sudo -u www-data php /var/www/nextcloud/occ maintenance:mode --off
```

## Логи

```bash
journalctl -u postfix -f          # SMTP в реальном времени
journalctl -u dovecot -f          # IMAP/LMTP
tail -f /var/log/mail.log         # общий лог почты
journalctl -u amavis -f           # антивирусная фильтрация
tail -f /var/www/nextcloud/data/nextcloud.log
```

## Типичные проблемы

**Письма уходят в спам.** Проверьте DNS-записи SPF, DKIM и DMARC (таблица выше).

**Антивирус не срабатывает / `clamd` ругается на базы.** Базы ClamAV не скачались (типично для доступа из РФ — см. раздел про ClamAV). Проверьте `ls -lh /var/lib/clamav/` и догрузите.

**Не приходит входящая почта.** Проверьте, что порт 25 открыт и не заблокирован хостером, что MX указывает на сервер, и смотрите `tail -f /var/log/mail.log` во время теста.

**Не проходит авторизация в клиенте.** Проверьте: `doveadm auth test ivan@<домен> <пароль>`. Логин — это полный адрес с `@домен`.

## Сертификаты Let's Encrypt

Certbot обновляет сертификаты автоматически. Вручную:

```bash
certbot renew --dry-run    # тест без реального обновления
certbot renew              # обновить, если подходит срок
systemctl reload postfix dovecot nginx
```

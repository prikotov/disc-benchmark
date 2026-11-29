# Почтовый сервер ai-aid.pro для ИИ-агентов

Решение владельца (2026-11-29): развивать собственный почтовый сервер —
независимость от сторонних почтовых сервисов (риск утечки, закрытия,
ограничений). Домен `ai-aid.pro`, ящики — для ИИ-агентов (чтение +
отправка). Фундамент уже стоял: postfix с SPF/DKIM/DMARC (см. `../INFRA.md`).

## Статус

**Ядро развёрнуто и проверено 2026-11-29** (см. «Уроки обкатки» — один
инцидент firewalld при установке, восстановлен через внешний SSH :2222).

| Компонент | Состояние |
|---|---|
| postfix — приём MX (25) | работает, слушает 0.0.0.0; извне ожидает проброс роутера |
| postfix — submission (587, TLS+логин) | работает, привязка «логин → свой From» |
| dovecot — IMAP (143/993) | работает, системная авторизация, mbox |
| Ящик agent0@ai-aid.pro | создан, полный цикл 587→доставка→IMAP ✓ |
| TLS | self-signed (`mail.ai-aid.pro`); LE — после DNS-записи |
| Доступ | firewalld зона `mail-lan`: только с 192.168.0.0/24 (ssh первым!) |

## Схема

```
Интернет ──25──► роутер ──► postfix (приём @ai-aid.pro, mydestination)
                                │
Агенты (LAN/sandbox) ──587────► postfix submission (STARTTLS + SASL dovecot,
                                │        sender_login_maps: From = свой ящик)
Агенты ──143/993 IMAP─────────► dovecot (mbox системного пользователя)
```

- ящик агента = системный пользователь с `nologin` + группа `mail`
  (иначе dovecot не может fchown служебных каталогов — см. уроки);
- пароли выдаются агентам через env раннера (файлы вне репо; образец
  хранения — `/home/dp/.agent-mail-creds` на minisforum, 600);
- `sender_login_maps` (`/etc/postfix/sender_login`): агент не может
  отправить от чужого адреса;
- приём только для `mydestination` — open-relay невозможен; AUTH на 25
  отсутствует — брутфорсить нечего.

## Провижининг нового агентского ящика

```bash
AGENT=<имя>
sudo useradd -m -s /sbin/nologin $AGENT
sudo usermod -aG mail $AGENT                      # обязательно: fchown dovecot
echo "$AGENT:$(openssl rand -hex 12)" | sudo chpasswd
printf "%s@ai-aid.pro %s\n" "$AGENT" "$AGENT" | sudo tee -a /etc/postfix/sender_login
sudo postmap /etc/postfix/sender_login
sudo systemctl reload postfix                     # иначе From-мэп не подхватится
# mkdir ~/mail с правами agent:mail создастся при первом IMAP-входе
# ошибка fchown в dovecot-логе = забыли usermod -aG mail
```

## Осталось от владельца

1. **DNS (reg.ru)**: `A mail.ai-aid.pro → 90.188.12.103`; после —
   замена self-signed на Let's Encrypt (сделает ассистент);
2. **DNS (reg.ru)**: `MX ai-aid.pro → 10 mail.ai-aid.pro` — входящая
   почта из интернета (после проброса роутера);
3. **Роутер**: проброс 25 → aserv (входящая MX-почта); опционально
   993/465 для удалённого доступа владельца;
4. **Провайдер IP**: запросить **PTR** `90.188.12.103 → ai-aid.pro` —
   ключевое для доставляемости исходящих (спам-размещение у Gmail
   сейчас именно из-за отсутствия rDNS);
5. Утвердить схему имён агентских ящиков (`<роль>-<номер>@ai-aid.pro`?).

## Уроки обкатки (2026-11-29)

- **firewalld source-зона удалённо — только ssh-первым**. Зона
  `mail-lan` с source 192.168.0.0/24 была применена без сервиса ssh →
  весь LAN отрезан от aserv (ssh/443/80 с домашних машин). Восстановлено
  через внешний SSH-порт 2222 (проброшен роутером; снаружи source — не
  LAN → default-зона, ssh разрешён; туннель через www1:
  `ProxyCommand="ssh -p 43122 -W %h:%p root@89.110.118.115"`, порт 2222).
  Правило операции: в новую зону первым добавлять текущий управляющий
  сервис, затем source, затем остальное; после reload — сразу проверять
  доступ из второго терминала.
- **postfix: смена `inet_interfaces` не применяется reload'ом** — только
  `systemctl restart postfix` (симптом: слушает по-старому loopback при
  актуальном `postconf inet_interfaces`).
- **dovecot: fchown(/home/<user>/mail, group=mail) failed** — новый
  системный пользователь без группы `mail`; лечение `usermod -aG mail`
  (и/или создать `~/mail` c owner `user:mail` 0770).
- **firewalld: сервиса `submission` может не быть** в базе — добавлять
  как `--add-port=587/tcp`.
- **Проверка SMTP-баннера: `head -c N` не годится** — баннер короче N,
  head ждёт до таймаута и «закрыто» даже у здорового сервера. Читать
  строку: `read -r l <&3`. Первый внешний тест «25 закрыт» был таким
  ложным.
- **postfix `smtpd_peername_lookup`**: по умолчанию yes — smtpd делает
  обратный DNS клиента ПЕРЕД баннером; резолвер роутера (192.168.0.1)
  поглощает PTR-запросы → smtpd висит 30+ сек до приветствия. Лечение:
  `postconf -e smtpd_peername_lookup=no` + restart.
- **firewalld: два пути трафика = две зоны**. mail-lan (source LAN)
  открывает порты только для домашних машин; трафик из интернета идёт
  через `public` — для внешнего 25 нужно `firewall-cmd --permanent
  --zone=public --add-service=smtp` (сделано 2026-11-29). Симптом
  пропуска: LAN-подключения работают, внешние молча не доходят.
- **Диагностика внешнего 25**: tcpdump на aserv во время попытки извне —
  0 пакетов = блок до сервера (роутер/провайдер), пакеты есть = локальный
  firewall. Hairpin (LAN → публичный IP) отличает: «нет маршрута» от
  роутера = правило переадресации не активно.
- Наивный поиск токена в письме (по raw payload/encoded Subject) не
  работает: MIME-base64 тела и RFC2047-Subject — декодировать
  (`get_payload(decode=True)`, `decode_header`).

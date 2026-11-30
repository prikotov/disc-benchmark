# aserv: провижининг прод-деплоя команд

Одноразовые шаги на aserv (ai-aid.pro) перед серией полных прогонов.
Схема проверена тестовым стендом 2026-11-28 и обкатана на проде
2026-11-29 (результаты — в `../INFRA.md` §3). Секреты в этот файл и в
git не попадают: значения подставляются владельцем на сервере.

## Статус

**Выполнен 2026-11-29** (ассистентом, по поручению владельца): юзер
`disc`, пул `wwwdisc`, nginx-блок (без секретов — плейсхолдеры
закомментированы), rrsync, ключ + authorized_keys, `.env.local`
дополнен `DISC_DEPLOY_*`. Конец-в-конец проверен: PHP исполняется,
open_basedir режет `/etc/passwd` и прод task, статика 200, pull и shell
отвергаются, снос версии работает.

**Осталось от владельца**: вписать значения секретов в `fastcgi_param`
(SMTP DSN, LLM-ключ) в `/etc/nginx/conf.d/task.ai-aid.pro.conf`, когда
будут выданы для продакшена (раскомментировать 4 строки).

## 1. Пользователь и каталог

```bash
sudo useradd -m -s /bin/bash disc          # shell нужен владельцу каталога,
                                            # агенту он недоступен (rrsync -wo)
sudo mkdir -p /srv/disc
sudo chown disc:disc /srv/disc
sudo chmod 751 /srv/disc                   # x без r для others: nginx проходит,
                                            # листинг запрещён
```

## 2. Пул php-fpm `wwwdisc` (второй слой изоляции)

`/etc/php-fpm.d/wwwdisc.conf`:

```ini
[wwwdisc]
user = disc
group = disc
listen = /run/php-fpm/wwwdisc.sock
listen.acl_users = nginx
pm = dynamic
pm.max_children = 4
pm.start_servers = 1
pm.min_spare_servers = 1
pm.max_spare_servers = 2
php_admin_value[open_basedir] = /srv/disc
php_admin_value[error_log] = /var/log/php-fpm/wwwdisc-error.log
php_admin_flag[log_errors] = on
```

```bash
sudo systemctl enable --now php-fpm && sudo systemctl reload php-fpm
```

(Отдельный пул — чтобы код команд выполнялся юзером `disc`, а не
apache/wwwtask; `php_admin_value` в пуле — второй слой после
per-request `PHP_VALUE` из nginx. Лог пула:
`/var/log/php-fpm/wwwdisc-error.log`.)

## 3. Nginx: generic-блок для всех версий

Вставить в `server { server_name task.ai-aid.pro; … }`
(`/etc/nginx/conf.d/task.ai-aid.pro.conf`) **до** существующего
`location ~ \.php$` (модификатор `^~` бьёт regex независимо от порядка).
Бэкап: `task.ai-aid.pro.conf.bak-20261129-disc`.

```nginx
    # ---- DISC team deployments (generic; версия = каталог /srv/disc/disc-v-*) ----
    location ^~ /disc-v- {
        root /srv/disc;                     # ОБЯЗАТЕЛЬНО: иначе унаследует
                                            # docroot прод-сервера («Primary
                                            # script unknown»)
        try_files $uri $uri/ =404;

        location ~ ^/disc-v-(?<ver>[^/]+)(?<rest>/.*)\.php$ {
            include fastcgi_params;
            fastcgi_pass unix:/run/php-fpm/wwwdisc.sock;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            fastcgi_param PHP_VALUE "open_basedir=/srv/disc/disc-v-$ver
upload_tmp_dir=/srv/disc/disc-v-$ver/var/tmp";
            # секреты продакшена: значения вписывает владелец, в git не
            # попадают; код команд читает их из $_SERVER
            # fastcgi_param DISC_SMTP_DSN "<из .env.local владельца>";
            # fastcgi_param DISC_LLM_BASE_URL "<…>";
            # fastcgi_param DISC_LLM_MODEL "<…>";
            # fastcgi_param DISC_LLM_KEY "<…>";
        }
    }
```

Проверено на nginx 1.20.1: root-паттерн + захват `$ver` в php-локейшне;
паттерн с `alias` — сломан (не использовать). После вставки:
`nginx -t && systemctl reload nginx`.

## 4. rrsync (канал деплоя без shell)

В tarball rsync лежит в `support/` (в репо-мастере путь другой — 404):

```bash
curl -fsSL -o /tmp/rr.tar.gz https://download.samba.org/pub/rsync/src/rsync-3.2.7.tar.gz
cd /tmp && tar -xzf rr.tar.gz rsync-3.2.7/support/rrsync
sudo install -m 0755 rsync-3.2.7/support/rrsync /usr/local/bin/rrsync
```

## 5. SSH-ключ и forced command

```bash
ssh-keygen -t ed25519 -f ~/.disc-keys/disc-deploy -C disc-deploy -N ""
sudo mkdir -p /home/disc/.ssh && sudo chown disc:disc /home/disc/.ssh
printf 'command="/usr/local/bin/rrsync -wo /srv/disc",from="<IP владельца>",no-port-forwarding,no-agent-forwarding,no-X11-forwarding %s\n' \
  "$(cat ~/.disc-keys/disc-deploy.pub)" \
  | sudo tee /home/disc/.ssh/authorized_keys >/dev/null
sudo chown disc:disc /home/disc/.ssh/authorized_keys && sudo chmod 600 /home/disc/.ssh/authorized_keys
```

- `rrsync -wo` — канал только заливка: без shell, без чтения
  (включая собственные файлы — они есть у команды локально).
- `from=` — aserv видит машины домашней сети по их LAN-адресу;
  фактический `from="192.168.0.33"` (minisforum, машина раннера).

## 6. Проверка конца-в-конец (выполнена)

```bash
# с машины владельца:
rsync -e "ssh -i ~/.disc-keys/disc-deploy" -rltD --chmod=D755,F644 \
  <тестовый каталог>/ disc@aserv:disc-v-selfcheck/
curl -fsS "https://task.ai-aid.pro/disc-v-selfcheck/"        # 200 + вывод index.php
ssh -i ~/.disc-keys/disc-deploy disc@aserv 'ls /'            # ДОЛЖЕН быть отказ (rrsync)
rsync -e "ssh -i ~/.disc-keys/disc-deploy" \
  disc@aserv:disc-v-selfcheck/ /tmp/pull/                    # ДОЛЖЕН быть отказ (-wo)
# снос тестовой версии: содержимое — каналом, каталог — руками:
rsync -e "ssh -i ~/.disc-keys/disc-deploy" -a --delete empty/ disc@aserv:disc-v-selfcheck/
sudo rm -rf /srv/disc/disc-v-selfcheck
```

## Уроки обкатки (2026-11-29)

- **rrsync-путь относительный**: таргет `disc@aserv:disc-v-<имя>/` —
  **без** `/srv/disc` (jail подставляет корень сам; абсолютные пути
  заворачиваются под него же).
- **`--chmod=D755,F644` обязателен**: rsync `-a` тащит права источника
  (mktemp даёт 700 — nginx не читает статику). Деплой всегда с
  `--chmod`.
- **`root /srv/disc;` внутри location** — иначе наследуется docroot
  прод-сервера и fpm отвечает «Primary script unknown».
- **Первый HTTP-чек после правки вернул 404 при живом сервере** — вероятная
  причина: гон reload (старый воркер отработал запрос в момент
  перезагрузки); CDN-кэш исключён — DNS на reg.ru, CDN нет. Cache-buster
  `?cb=$(date +%s)` в первых проверках — полезная привычка.
- open_basedir per-version подтверждён на проде: `/etc/passwd` и
  `/var/www/task` BLOCKED, свои файлы OK; секреты через
  `fastcgi_param` → `getenv()` доставляются.

## Переменные для раннера (записаны в `.env.local`)

| env | значение |
|---|---|
| `DISC_DEPLOY_HOST` | `aserv` |
| `DISC_DEPLOY_USER` | `disc` |
| `DISC_DEPLOY_ROOT` | `/srv/disc` (rsync-таргет — `disc@aserv:disc-v-<имя>/`) |
| `DISC_DEPLOY_KEY_FILE` | `/home/dp/.disc-keys/disc-deploy` |

Ключ раннером загружается в `ssh-agent`, в песочницу идёт только сокет —
агент пользуется ключом, но прочитать его не может.

## Файрвол: инцидент mail-lan (2026-11-29) и финальная схема

**Что произошло.** Для почты была создана source-зона `mail-lan`
(source 192.168.0.0/24) с перечнем только «своих» сервисов
(ssh/imap/imaps/smtp/587). Source-зона перехватывает ВЕСЬ трафик
из подсети и запрещает всё, что не перечислено → для LAN были
отрезаны прочие сервисы aserv (mariadb 3306, rabbitmq 5672/15672,
memcached 11211, node 3000, 4443, cockpit и др.). Первое
восстановление (после обрыва ssh) вернуло ssh, но инвентаризацию
сервера не провело — жалоба владельца на «сломанные сервисы»
обоснована полностью.

**Откат владельцем.** Зона `mail-lan` отсоединена от источников
(осталась определена, инертна), потребности почты выданы точечными
rich-rules в зоне `public`:

```
rule family="ipv4" source address="192.168.0.0/24"
     port port="143|587|993" protocol="tcp" accept
```

**Финальная схема (после отката, проверена).** Активна только зона
`public` (enp2s0, kvmbr0): services `cockpit dhcpv6-client http https
mysql postgresql smtp ssh`, ports `5900 15672 11211 5672 9000 9001
3000 4443`, плюс rich-rules почты для LAN. Проверено после отката:
LAN → aserv 22/25/80/443/587/143/993/3306/5672/3000 ✓; 25 из WAN ✓;
почтовый цикл agent0 587→993 ✓; prod-сайты 443 ✓.

**Правила на будущее (жёстко):**
1. На общем сервере firewall правится только владельцем или по его
   прямому поручению; ассистент предлагает дифф, не применяет сам.
2. До любой правки — полный инвентарь слушающих портов
   (`ss -ltnp`) и владельческих сервисов; после — верификация КАЖДОГО
   пункта инвентаря, а не только своих.
3. Source-зоны на shared-сервере не создавать: доступ по подсети —
   через rich-rules в активной зоне (не перехватывают прочий трафик).
4. Инертная зона `mail-lan` осталась в определениях — кандидат на
   удаление (решение владельца).

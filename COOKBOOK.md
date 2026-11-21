<a id="top"></a>

<div align="center">

# 🍳 Bash Cookbook

### 15 практических рецептов для реальных задач

[![Bash](https://img.shields.io/badge/GNU%20Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)](https://www.gnu.org/software/bash/)
[![ShellCheck](https://img.shields.io/badge/ShellCheck-✓_passed-4EAA25?style=for-the-badge)](https://www.shellcheck.net/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](./LICENSE)
[![← README](https://img.shields.io/badge/←_Назад_в_README-blue?style=for-the-badge)](./README.md)

```text
    ╔══════════════════════════════════════════════════════════╗
    ║   Копируй → Сохрани → chmod +x → Запускай                ║
    ║   Каждый рецепт самодостаточен и проверен линтером       ║
    ╚══════════════════════════════════════════════════════════╝
```

**15 готовых скриптов · без зависимостей · с комментариями · с примерами запуска**

</div>

---

> 🧭 **Как пользоваться:** выберите рецепт из оглавления → скопируйте код в файл с расширением `.sh` → `chmod +x file.sh` → прочитайте, что он делает → запускайте.
>
> ⚠️ **Безопасность:** перед запуском любого скрипта (особенно с `rm`, `mv`, работой от `root`) убедитесь, что понимаете его поведение. Все примеры написаны так, чтобы вы могли их спокойно адаптировать.

---

## 📖 Оглавление

| # | Рецепт | Что делает |
|:-:|--------|------------|
| 1 | [💾 Backup с ротацией](#1--backup-с-ротацией) | Резервное копирование с автоочисткой старых копий |
| 2 | [🖥 Мониторинг диска](#2--мониторинг-диска-с-алертом-в-telegram) | Алерт в Telegram при заполнении диска |
| 3 | [🌐 Проверка URL](#3--проверка-доступности-сайтов) | Параллельный пинг списка сайтов |
| 4 | [📊 CSV → JSON](#4--csv--json-конвертер) | Конвертация CSV в JSON через awk |
| 5 | [🔐 Генератор паролей](#5--генератор-паролей) | Криптостойкие пароли |
| 6 | [📝 Батч-переименование](#6--батч-переименование-файлов) | Массовое переименование с dry-run |
| 7 | [🔁 Watchdog](#7--watchdog-для-процесса) | Перезапуск упавших процессов |
| 8 | [🚀 Деплой](#8--скрипт-деплоя) | Build → copy → restart с rollback |
| 9 | [📄 Логирование](#9--логирование-вывода-команды-с-таймстампами) | Вывод команды с timestamp-ами |
| 10 | [🔍 Интерактивный выбор](#10--интерактивный-поиск-и-действия-по-файлам) | fzf + find для выбора файлов |
| 11 | [🧪 Тесты на bats](#11--скелет-тестируемого-скрипта--bats) | Скелет тестируемого скрипта + CI |
| 12 | [🗑 Безопасное удаление](#12--безопасное-удаление-с-корзиной) | rm → в корзину с журналом |
| 13 | [📈 Отчёт о системе](#13--генератор-отчёта-о-состоянии-системы) | Топ-процессы, диски, uptime |
| 14 | [🔎 Валидация конфигов](#14--валидация-jsonyaml-конфигов) | Проверка JSON/YAML в каталоге |
| 15 | [🎨 Цветной вывод](#15--цветной-вывод) | Готовые ANSI-функции для логов |

---

## 🧰 Общие принципы

Все рецепты следуют одному стилю:

- ✅ `#!/usr/bin/env bash` — не хардкодьте путь
- ✅ `set -euo pipefail` — падайте громко и рано
- ✅ `IFS=$'\n\t'` — не ломайтесь на пробелах в именах
- ✅ `local` в функциях — не засоряйте окружение
- ✅ `trap cleanup EXIT` — убирайте за собой
- ✅ `readonly` для констант — не перезапишете случайно
- ✅ Пишите в `stderr` (`>&2`) для логов
- ✅ Проверяйте `shellcheck script.sh` перед коммитом

---

## 1. 💾 Backup с ротацией

Резервирует каталог в `.tar.gz`, хранит N последних копий, автоматически чистит старые.

```bash
#!/usr/bin/env bash
#
# backup.sh — резервное копирование с ротацией
# Использование: ./backup.sh -s /path/to/src -d /path/to/backups -n 7

set -euo pipefail
IFS=$'\n\t'

readonly SCRIPT_NAME="$(basename "$0")"

usage() {
    cat <<EOF
Usage: $SCRIPT_NAME -s SRC -d DST [-n KEEP] [-h]

  -s SRC    Исходный каталог (обязательно)
  -d DST    Каталог для бэкапов (обязательно)
  -n KEEP   Сколько копий хранить (по умолчанию 7)
  -h        Справка
EOF
}

log() { printf '[%s] %s\n' "$(date +'%F %T')" "$*" >&2; }
die() { log "ERROR: $*"; exit 1; }

main() {
    local src="" dst="" keep=7

    while getopts ":s:d:n:h" opt; do
        case $opt in
            s) src="$OPTARG" ;;
            d) dst="$OPTARG" ;;
            n) keep="$OPTARG" ;;
            h) usage; exit 0 ;;
            :) die "Опция -$OPTARG требует аргумента" ;;
            \?) die "Неизвестная опция: -$OPTARG" ;;
        esac
    done

    [[ -n "$src" ]] || { usage; die "Не указан источник (-s)"; }
    [[ -d "$src" ]] || die "Каталог не найден: $src"
    [[ "$keep" =~ ^[0-9]+$ ]] || die "-n должно быть числом"

    mkdir -p "$dst"

    local stamp
    stamp="$(date +%Y%m%d-%H%M%S)"
    local archive="$dst/backup-${stamp}.tar.gz"

    log "Архивирую $src → $archive"
    tar -czf "$archive" \
        -C "$(dirname "$src")" \
        "$(basename "$src")"

    local count
    count=$(find "$dst" -maxdepth 1 -name 'backup-*.tar.gz' | wc -l)
    if (( count > keep )); then
        log "Удаляю старые копии (было $count, оставляю $keep)"
        find "$dst" -maxdepth 1 -name 'backup-*.tar.gz' \
            | sort \
            | head -n "$((count - keep))" \
            | while read -r old; do
                log "  rm $old"
                rm -f "$old"
            done
    fi

    log "✅ Готово: $archive ($(du -h "$archive" | cut -f1))"
}

main "$@"
```

**Cron на каждый день в 3:00:**

```cron
0 3 * * * /usr/local/bin/backup.sh -s /var/www -d /backups -n 14 >> /var/log/backup.log 2>&1
```

<div align="right"><a href="#top">⬆ Наверх</a></div>

---

## 2. 🖥 Мониторинг диска с алертом в Telegram

Проверяет использование диска и шлёт сообщение, если порог превышен.

```bash
#!/usr/bin/env bash
#
# disk-alert.sh — алерт при заполнении диска
# Требуется: curl, TELEGRAM_BOT_TOKEN и TELEGRAM_CHAT_ID в окружении

set -euo pipefail

readonly THRESHOLD="${THRESHOLD:-85}"
readonly TOKEN="${TELEGRAM_BOT_TOKEN:?Не задан TELEGRAM_BOT_TOKEN}"
readonly CHAT="${TELEGRAM_CHAT_ID:?Не задан TELEGRAM_CHAT_ID}"

send_telegram() {
    local text="$1"
    curl -sS -X POST \
        "https://api.telegram.org/bot${TOKEN}/sendMessage" \
        -d "chat_id=${CHAT}" \
        -d "parse_mode=HTML" \
        --data-urlencode "text=${text}" \
        >/dev/null
}

main() {
    local host
    host="$(hostname -f 2>/dev/null || hostname)"
    local body=""
    local problems=0

    while IFS=' ' read -r fs size used avail pct mount; do
        [[ "$fs" == "Filesystem" ]] && continue
        local num=${pct%\%}
        if (( num >= THRESHOLD )); then
            body+="🔴 <b>${mount}</b>: ${used}/${size} (${pct})"$'\n'
            ((problems++))
        fi
    done < <(df -P | tail -n +2)

    if (( problems > 0 )); then
        send_telegram "⚠️ <b>${host}</b> — диск заполнен:
${body}"
        echo "Отправлен алерт: $problems разделов" >&2
        exit 1
    fi

    echo "OK: всё в норме" >&2
}

main "$@"
```

<div align="right"><a href="#top">⬆ Наверх</a></div>

---

## 3. 🌐 Проверка доступности сайтов

Параллельно пингует список URL, сообщает о недоступных.

```bash
#!/usr/bin/env bash
#
# url-check.sh — проверка доступности URL
# Использование: ./url-check.sh urls.txt

set -euo pipefail

readonly FILE="${1:?Usage: $0 urls.txt}"
readonly TIMEOUT=5
readonly THREADS=10

check_one() {
    local url="$1"
    local code
    code=$(curl -s -o /dev/null -w '%{http_code}' \
        --max-time "$TIMEOUT" -L "$url" 2>/dev/null || echo "000")

    if [[ "$code" =~ ^[23] ]]; then
        printf '✅ %-3s %s\n' "$code" "$url"
        return 0
    else
        printf '❌ %-3s %s\n' "$code" "$url"
        return 1
    fi
}

export -f check_one
export TIMEOUT

bad=$(xargs -a "$FILE" -P "$THREADS" -I{} bash -c 'check_one "$@"' _ {} | tee /dev/stderr | grep -c '❌' || true)

echo
echo "Недоступно: $bad"
(( bad == 0 ))
```

**Файл `urls.txt`:**

```
https://google.com
https://github.com
https://example.com
```

<div align="right"><a href="#top">⬆ Наверх</a></div>

---

## 4. 📊 CSV → JSON конвертер

Превращает CSV с заголовком в JSON-массив (через `awk`, без зависимостей).

```bash
#!/usr/bin/env bash
#
# csv2json.sh — простой CSV → JSON
# Использование: ./csv2json.sh data.csv > data.json
# Ограничения: без вложенных кавычек, без \n внутри полей

set -euo pipefail

readonly FILE="${1:?Usage: $0 file.csv}"

awk -F',' '
NR == 1 {
    for (i = 1; i <= NF; i++) header[i] = $i
    next
}
{
    if (count++) printf ",\n"
    printf "  {\n"
    for (i = 1; i <= NF; i++) {
        val = $i
        gsub(/"/, "\\\"", val)
        gsub(/\\/, "\\\\", val)
        printf "    \"%s\": \"%s\"%s\n", header[i], val, (i < NF ? "," : "")
    }
    printf "  }"
}
BEGIN { printf "[\n" }
END   { printf "\n]\n" }
' "$FILE"
```

**Проверка:**

```bash
echo "name,age,city" > people.csv
echo "Alice,30,Moscow" >> people.csv
echo "Bob,25,SPb" >> people.csv

./csv2json.sh people.csv | jq .
```

```json
[
  {"name": "Alice", "age": "30", "city": "Moscow"},
  {"name": "Bob", "age": "25", "city": "SPb"}
]
```

> 💡 Для настоящего CSV с кавычками используйте `python -c 'import csv,json,sys; ...'` или `mlr --icsv --ojson cat`.

<div align="right"><a href="#top">⬆ Наверх</a></div>

---

## 5. 🔐 Генератор паролей

Криптостойкий пароль через `/dev/urandom` или `openssl`.

```bash
#!/usr/bin/env bash
#
# genpass.sh — генератор паролей
# Использование: ./genpass.sh [длина] [--no-symbols]

set -euo pipefail

readonly length="${1:-24}"
readonly extra="${2:-}"

readonly CHARS='A-Za-z0-9!@#$%^&*()_+-=[]{}|;:,.<>?'

if [[ "$extra" == "--no-symbols" ]]; then
    readonly SET='A-Za-z0-9'
else
    readonly SET="$CHARS"
fi

if command -v openssl >/dev/null 2>&1; then
    openssl rand -base64 $(( length * 2 )) \
        | tr -dc "$SET" \
        | head -c "$length"
    echo
elif [[ -r /dev/urandom ]]; then
    LC_ALL=C tr -dc "$SET" < /dev/urandom | head -c "$length"
    echo
else
    echo "ERROR: нет openssl и /dev/urandom" >&2
    exit 1
fi
```

**Использование:**

```bash
./genpass.sh                   # 24 символа
./genpass.sh 32                # 32 символа
./genpass.sh 16 --no-symbols   # только буквы и цифры
```

<div align="right"><a href="#top">⬆ Наверх</a></div>

---

## 6. 📝 Батч-переименование файлов

Массово переименовывает по строке с `--dry-run` по умолчанию.

```bash
#!/usr/bin/env bash
#
# rename.sh — батч-переименование
# Использование:
#   ./rename.sh -p 'old' -r 'new' [-f] files...
#   без -f = dry-run, с -f = применить

set -euo pipefail

pattern=""
replacement=""
apply=0

while getopts ":p:r:fnh" opt; do
    case $opt in
        p) pattern="$OPTARG" ;;
        r) replacement="$OPTARG" ;;
        f) apply=1 ;;
        n) apply=0 ;;
        h) echo "Usage: $0 -p 'old' -r 'new' [-f] files..."; exit 0 ;;
        *) exit 1 ;;
    esac
done
shift $((OPTIND - 1))

[[ -n "$pattern" ]] || { echo "Не указан -p" >&2; exit 1; }
[[ $# -gt 0 ]] || { echo "Нет файлов" >&2; exit 1; }

for f in "$@"; do
    [[ -e "$f" ]] || { echo "Нет файла: $f" >&2; continue; }

    new="${f//$pattern/$replacement}"
    if [[ "$f" == "$new" ]]; then
        continue
    fi

    if (( apply )); then
        mv -v -- "$f" "$new"
    else
        printf 'WOULD: %s → %s\n' "$f" "$new"
    fi
done

(( apply )) || echo -e "\n💡 Dry-run. Для применения добавьте -f"
```

**Пример:**

```bash
./rename.sh -p '.jpeg' -r '.jpg' *.jpeg        # dry-run
./rename.sh -f -p '.jpeg' -r '.jpg' *.jpeg     # применить
```

<div align="right"><a href="#top">⬆ Наверх</a></div>

---

## 7. 🔁 Watchdog для процесса

Перезапускает упавший процесс, логирует, защищается от циклов.

```bash
#!/usr/bin/env bash
#
# watchdog.sh — перезапуск процесса при падении
# Использование: ./watchdog.sh "python3 app.py"

set -uo pipefail

readonly CMD="${*:?Usage: $0 \"command to run\"}"
readonly LOG="/var/log/watchdog.log"
readonly SLEEP=5

log() { printf '[%s] %s\n' "$(date +'%F %T')" "$*" | tee -a "$LOG" >&2; }

trap 'log "Получен сигнал, останавливаюсь"; exit 0' INT TERM

restarts=0

while true; do
    log "Старт: $CMD (перезапуск #$restarts)"
    start_time=$(date +%s)

    # shellcheck disable=SC2086
    eval "$CMD"
    exit_code=$?

    runtime=$(( $(date +%s) - start_time ))
    log "Упал с кодом $exit_code после ${runtime}s"

    if (( runtime > 60 )); then
        restarts=0
    else
        ((restarts++))
    fi

    if (( restarts > 5 )); then
        log "❌ Слишком много падений подряд, выхожу"
        exit 1
    fi

    sleep "$SLEEP"
done
```

**systemd-сервис** — `/etc/systemd/system/watchdog-app.service`:

```ini
[Unit]
Description=Watchdog: my app
After=network.target

[Service]
Type=simple
User=myuser
ExecStart=/usr/local/bin/watchdog.sh "cd /opt/app && python3 app.py"
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

<div align="right"><a href="#top">⬆ Наверх</a></div>

---

## 8. 🚀 Скрипт деплоя

Классический build → copy → restart с rollback.

```bash
#!/usr/bin/env bash
#
# deploy.sh — простой деплой статики или артефакта
# Использование: ./deploy.sh [-e staging|production]

set -euo pipefail

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly TIMESTAMP="$(date +%Y%m%d-%H%M%S)"

log() { printf '[%s] %s\n' "$(date +%T)" "$*" >&2; }
die() { log "❌ $*"; exit 1; }

declare -A HOSTS=(
    [staging]="deploy@staging.example.com"
    [production]="deploy@prod-01.example.com"
)
declare -A PATHS=(
    [staging]="/var/www/staging"
    [production]="/var/www/app"
)

env="staging"
while getopts ":e:h" opt; do
    case $opt in
        e) env="$OPTARG" ;;
        h) echo "Usage: $0 [-e staging|production]"; exit 0 ;;
    esac
done

[[ -v "HOSTS[$env]" ]] || die "Неизвестное окружение: $env"
readonly HOST="${HOSTS[$env]}"
readonly REMOTE_PATH="${PATHS[$env]}"

log "🚀 Деплой в $env ($HOST:$REMOTE_PATH)"

log "→ Сборка..."
cd "$SCRIPT_DIR"
npm ci --silent
npm run build
[[ -d dist ]] || die "Нет каталога dist после сборки"

log "→ Упаковка..."
tar -czf "/tmp/app-${TIMESTAMP}.tar.gz" -C dist .

log "→ Загрузка..."
scp "/tmp/app-${TIMESTAMP}.tar.gz" "$HOST:/tmp/"

log "→ Установка (с сохранением предыдущей версии)..."
ssh "$HOST" bash -s <<EOF
set -euo pipefail
cd "$REMOTE_PATH/.."
tar -xzf /tmp/app-${TIMESTAMP}.tar.gz -C "$(basename "$REMOTE_PATH").new"
if [[ -d "$REMOTE_PATH" ]]; then
    mv "$REMOTE_PATH" "${REMOTE_PATH}.prev-${TIMESTAMP}"
fi
mv "${REMOTE_PATH}.new" "$REMOTE_PATH"
rm /tmp/app-${TIMESTAMP}.tar.gz
EOF

log "→ Перезагрузка сервиса..."
ssh "$HOST" "sudo systemctl reload nginx"

log "✅ Деплой завершён: $env"
log "   Rollback: ssh $HOST 'mv ${REMOTE_PATH}.prev-${TIMESTAMP} $REMOTE_PATH'"
```

<div align="right"><a href="#top">⬆ Наверх</a></div>

---

## 9. 📄 Логирование вывода команды с таймстампами

Оборачивает команду, добавляя время к каждой строке.

```bash
#!/usr/bin/env bash
#
# logwrap.sh — выполнить команду с timestamp-ами на каждой строке
# Использование: ./logwrap.sh "make build" >> build.log

set -euo pipefail

readonly CMD="$*"
[[ -n "$CMD" ]] || { echo "Usage: $0 \"command\"" >&2; exit 1; }

log_with_ts() {
    while IFS= read -r line; do
        printf '[%s] %s\n' "$(date +'%F %T')" "$line"
    done
}

set -o pipefail
eval "$CMD" 2>&1 | log_with_ts
```

**Использование:**

```bash
./logwrap.sh "npm run build" > build-$(date +%F).log
```

<div align="right"><a href="#top">⬆ Наверх</a></div>

---

## 10. 🔍 Интерактивный поиск и действия по файлам

Комбинация `fzf` + `find` для выбора и обработки файлов.

```bash
#!/usr/bin/env bash
#
# pick.sh — выбрать файл через fzf и выполнить действие
# Требуется: fzf
# Использование: ./pick.sh [-e|-c|-v]

set -euo pipefail

command -v fzf >/dev/null || { echo "Установите fzf" >&2; exit 1; }

action="view"
while getopts ":ecvh" opt; do
    case $opt in
        e) action="edit" ;;
        c) action="cat" ;;
        v) action="view" ;;
        h) echo "Usage: $0 [-e|-c|-v]"; exit 0 ;;
    esac
done

if command -v fd >/dev/null; then
    selected=$(fd --type f --hidden --exclude .git \
        | fzf --preview 'bat --color=always {} 2>/dev/null || head -50 {}')
else
    selected=$(find . -type f \
        -not -path '*/\.git/*' \
        -not -path '*/node_modules/*' \
        | fzf --preview 'head -50 {}')
fi

[[ -n "$selected" ]] || exit 0

case "$action" in
    edit) "${EDITOR:-vim}" "$selected" ;;
    cat)  cat "$selected" ;;
    view) less "$selected" ;;
esac
```

**Установка `fzf`:**

```bash
sudo apt install fzf        # Debian/Ubuntu
brew install fzf            # macOS
```

<div align="right"><a href="#top">⬆ Наверх</a></div>

---

## 11. 🧪 Скелет тестируемого скрипта + bats

**`greet.sh`:**

```bash
#!/usr/bin/env bash
set -euo pipefail

greet() {
    local name="${1:-Мир}"
    echo "Привет, ${name}!"
}

if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
    greet "$@"
fi
```

**`greet.bats`** (тесты через [bats-core](https://github.com/bats-core/bats-core)):

```bash
#!/usr/bin/env bats

setup() {
    source "$BATS_TEST_DIRNAME/greet.sh"
}

@test "приветствие без аргумента" {
    result="$(greet)"
    [ "$result" = "Привет, Мир!" ]
}

@test "приветствие с именем" {
    result="$(greet "Alice")"
    [ "$result" = "Привет, Alice!" ]
}

@test "приветствие с русским именем" {
    result="$(greet "Иван")"
    [ "$result" = "Привет, Иван!" ]
}
```

**CI для GitHub Actions** — `.github/workflows/shell.yml`:

```yaml
name: Shell CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: ShellCheck
        uses: ludeeus/action-shellcheck@master
        with:
          scandir: './scripts'

      - name: Установить bats
        run: sudo apt-get install -y bats

      - name: Запустить тесты
        run: bats tests/
```

<div align="right"><a href="#top">⬆ Наверх</a></div>

---

## 12. 🗑 Безопасное удаление с корзиной

Вместо `rm -rf` — в корзину, с возможностью восстановления.

```bash
#!/usr/bin/env bash
#
# safe-rm.sh — удаление в ~/.trash с журналом
# Использование: ./safe-rm.sh files...

set -euo pipefail

readonly TRASH="${HOME}/.trash"
readonly JOURNAL="${TRASH}/journal.log"

mkdir -p "$TRASH"

[[ $# -gt 0 ]] || { echo "Usage: $0 files..." >&2; exit 1; }

for path in "$@"; do
    [[ -e "$path" ]] || { echo "Нет: $path" >&2; continue; }

    stamp=$(date +%Y%m%d-%H%M%S)
    base=$(basename "$path")
    dest="${TRASH}/${stamp}-${base}"

    mv -- "$path" "$dest"
    printf '%s\t%s\t%s\n' "$stamp" "$(realpath "$path" 2>/dev/null || echo "$path")" "$dest" >> "$JOURNAL"
    echo "→ $path ⇢ $dest"
done

echo "🗑 В корзине: $TRASH (журнал: $JOURNAL)"
```

**Алиас** — в `~/.bashrc`:

```bash
alias rm='~/bin/safe-rm.sh'
```

<div align="right"><a href="#top">⬆ Наверх</a></div>

---

## 13. 📈 Генератор отчёта о состоянии системы

Собирает топ-5 процессов, использование диска, uptime, load average.

```bash
#!/usr/bin/env bash
#
# sysreport.sh — краткий отчёт о состоянии системы

set -euo pipefail

readonly OUT="${1:-/tmp/sysreport-$(date +%Y%m%d-%H%M%S).txt}"

{
    echo "════════════════════════════════════════"
    echo "  ОТЧЁТ О СИСТЕМЕ — $(date +'%F %T')"
    echo "════════════════════════════════════════"
    echo

    echo "▶ Хост: $(hostname -f 2>/dev/null || hostname)"
    echo "▶ Kernel: $(uname -r)"
    echo "▶ Uptime: $(uptime -p 2>/dev/null || uptime)"
    echo

    echo "── CPU / Load ──"
    cat /proc/loadavg 2>/dev/null || echo "н/д"
    echo

    echo "── Память ──"
    free -h 2>/dev/null || echo "н/д"
    echo

    echo "── Диски ──"
    df -h -x tmpfs -x devtmpfs
    echo

    echo "── Топ-5 процессов по CPU ──"
    ps -eo pid,user,%cpu,%mem,comm --sort=-%cpu | head -6
    echo

    echo "── Топ-5 процессов по RAM ──"
    ps -eo pid,user,%cpu,%mem,comm --sort=-%mem | head -6
    echo

    echo "── Открытые порты ──"
    if command -v ss >/dev/null; then
        ss -tulpn 2>/dev/null | head -20
    elif command -v netstat >/dev/null; then
        netstat -tulpn 2>/dev/null | head -20
    fi
    echo

    echo "── Активные пользователи ──"
    who 2>/dev/null || echo "н/д"
} > "$OUT"

echo "📄 Отчёт: $OUT"
```

<div align="right"><a href="#top">⬆ Наверх</a></div>

---

## 14. 🔎 Валидация JSON/YAML конфигов

Проверяет все конфиги в каталоге, сообщает об ошибках.

```bash
#!/usr/bin/env bash
#
# validate-configs.sh — валидация JSON и YAML
# Требуется: jq (JSON), yq (YAML)

set -euo pipefail

readonly DIR="${1:-.}"
errors=0

validate_json() {
    local f="$1"
    if jq empty "$f" 2>/dev/null; then
        printf '✅ %s\n' "$f"
    else
        printf '❌ %s\n' "$f"
        jq empty "$f" 2>&1 | sed 's/^/   /'
        ((errors++))
    fi
}

validate_yaml() {
    local f="$1"
    if yq eval '.' "$f" >/dev/null 2>&1; then
        printf '✅ %s\n' "$f"
    else
        printf '❌ %s\n' "$f"
        yq eval '.' "$f" 2>&1 | sed 's/^/   /'
        ((errors++))
    fi
}

echo "🔍 Проверяю конфиги в $DIR"
echo

while IFS= read -r -d '' f; do
    case "${f##*.}" in
        json) validate_json "$f" ;;
        yml|yaml) validate_yaml "$f" ;;
    esac
done < <(find "$DIR" -type f \( -name '*.json' -o -name '*.yml' -o -name '*.yaml' \) -print0)

echo
if (( errors > 0 )); then
    echo "❌ Ошибок: $errors"
    exit 1
fi
echo "✅ Все конфиги валидны"
```

<div align="right"><a href="#top">⬆ Наверх</a></div>

---

## 15. 🎨 Цветной вывод

Готовые ANSI-функции для красивого вывода в терминале.

```bash
#!/usr/bin/env bash
#
# colors.sh — готовые цветные функции
# Использование: source colors.sh

if [[ -t 1 ]] && command -v tput >/dev/null && [[ $(tput colors 2>/dev/null) -ge 8 ]]; then
    readonly RED=$(tput setaf 1)
    readonly GREEN=$(tput setaf 2)
    readonly YELLOW=$(tput setaf 3)
    readonly BLUE=$(tput setaf 4)
    readonly MAGENTA=$(tput setaf 5)
    readonly CYAN=$(tput setaf 6)
    readonly BOLD=$(tput bold)
    readonly DIM=$(tput dim)
    readonly RESET=$(tput sgr0)
else
    readonly RED="" GREEN="" YELLOW="" BLUE="" MAGENTA="" CYAN="" BOLD="" DIM="" RESET=""
fi

info()    { printf '%s[INFO]%s %s\n' "${CYAN}${BOLD}" "${RESET}" "$*"; }
success() { printf '%s[ OK ]%s %s\n' "${GREEN}${BOLD}" "${RESET}" "$*"; }
warn()    { printf '%s[WARN]%s %s\n' "${YELLOW}${BOLD}" "${RESET}" "$*" >&2; }
error()   { printf '%s[FAIL]%s %s\n' "${RED}${BOLD}" "${RESET}" "$*" >&2; }
die()     { error "$*"; exit 1; }
debug()   { [[ "${DEBUG:-0}" == "1" ]] && printf '%s[DBG ]%s %s\n' "${DIM}" "${RESET}" "$*" >&2; }
```

**Пример:**

```bash
source colors.sh
info "Начинаю обработку"
success "Готово"
warn "Файл отсутствует, пропускаю"
error "Не удалось подключиться"
```

<div align="right"><a href="#top">⬆ Наверх</a></div>

---

<div align="center">

## 🎉 Это все 15 рецептов

```text
╔════════════════════════════════════════════╗
║   Спасибо, что дочитали до конца!          ║
║   Нашли баг или хотите новый рецепт?       ║
║   → Откройте Issue или Pull Request        ║
╚════════════════════════════════════════════╝
```

[⬆️ Наверх](#top) · [📖 Вернуться в README](./README.md) · [📄 Лицензия](./LICENSE)

</div>

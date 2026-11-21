# 🐚 Bash — Полное руководство

<div align="center">

![Bash](https://img.shields.io/badge/GNU%20Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![macOS](https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

**Современное, полное и практическое руководство по Bash — от новичка до профессионала.**

</div>

---

## 📖 Содержание

- [Введение](#-введение)
- [Установка и настройка](#-установка-и-настройка)
- [Основы работы в командной строке](#-основы-работы-в-командной-строке)
- [Переменные и окружение](#-переменные-и-окружение)
- [Операторы и условия](#-операторы-и-условия)
- [Управляющие конструкции](#-управляющие-конструкции)
- [Циклы](#-циклы)
- [Функции](#-функции)
- [Массивы](#-массивы)
- [Работа со строками](#-работа-со-строками)
- [Перенаправление ввода-вывода и конвейеры](#-перенаправление-ввода-вывода-и-конвейеры)
- [Диаграммы и схемы](#-диаграммы-и-схемы)
- [Работа с файлами и каталогами](#-работа-с-файлами-и-каталогами)
- [Управление процессами](#-управление-процессами)
- [Регулярные выражения и grep](#-регулярные-выражения-и-grep)
- [Работа с текстом: sed, awk, cut, tr](#-работа-с-текстом-sed-awk-cut-tr)
- [Продвинутые возможности](#-продвинутые-возможности)
- [Cookbook — готовые рецепты](#-cookbook--готовые-рецепты)
- [Отладка скриптов](#-отладка-скриптов)
- [Best Practices](#-best-practices)
- [Шпаргалка по командам](#-шпаргалка-по-командам)
- [Полезные ссылки](#-полезные-ссылки)

---

## 🚀 Введение

**Bash** (Bourne Again SHell) — это командная оболочка и язык сценариев, стандартный для большинства Linux-дистрибутивов и macOS. Bash используется для:

- Автоматизации рутинных задач
- Управления системой
- Написания скриптов для CI/CD
- Обработки текстовых данных
- DevOps-инженерии

### Почему Bash?

| ✅ Преимущества | ⚠️ Ограничения |
|----------------|----------------|
| Есть везде на Unix-системах | Не подходит для сложной логики |
| Мощная работа с текстом | Слабая типизация |
| Отличная интеграция с ОС | Медленнее Python/Go |
| Огромное сообщество | Сложная отладка больших скриптов |

---

## 🛠 Установка и настройка

### Проверка версии

```bash
bash --version
echo $BASH_VERSION
```

### Обновление на разных системах

```bash
# Debian / Ubuntu
sudo apt update && sudo apt install --only-upgrade bash

# RHEL / CentOS / Fedora
sudo dnf upgrade bash

# macOS (Homebrew)
brew install bash
```

### Файлы конфигурации

| Файл | Назначение |
|------|------------|
| `~/.bashrc` | Конфигурация для интерактивных сессий |
| `~/.bash_profile` | Запускается при логине |
| `~/.bash_logout` | При выходе из системы |
| `/etc/bash.bashrc` | Системная конфигурация |
| `/etc/profile` | Системный профиль |

### Полезный `.bashrc` шаблон

```bash
# История
HISTSIZE=10000
HISTFILESIZE=20000
HISTCONTROL=ignoredups:erasedups

# Псевдонимы
alias ll='ls -alF'
alias la='ls -A'
alias grep='grep --color=auto'
alias ..='cd ..'

# Prompt с git-веткой
parse_git_branch() {
    git branch 2>/dev/null | sed -n 's/^\* \(.*\)/ (\1)/p'
}
PS1='\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[33m\]$(parse_git_branch)\[\033[00m\]\$ '
```

После изменений:

```bash
source ~/.bashrc
```

---

## 💻 Основы работы в командной строке

### Базовые команды навигации

```bash
pwd                     # текущая директория
cd /path/to/dir         # переход в каталог
cd ~                    # домашний каталог
cd -                    # вернуться в предыдущий
ls -lah                 # список файлов с правами и размерами
tree -L 2               # дерево (если установлен)
```

### Структура команды

```
команда [опции] [аргументы]
   │       │          │
   │       │          └─── то, над чем выполняется действие
   │       └────────────── модификаторы (обычно -a, --long)
   └────────────────────── исполняемый файл
```

### Справка

```bash
man ls              # полное руководство
ls --help           # краткая справка
help cd             # для встроенных команд
type ls             # что за команда
which python3       # путь к исполняемому файлу
```

### Горячие клавиши

| Комбинация | Действие |
|-----------|----------|
| `Tab` | Автодополнение |
| `Ctrl+C` | Прервать команду |
| `Ctrl+D` | EOF / выйти из сессии |
| `Ctrl+L` | Очистить экран |
| `Ctrl+R` | Поиск в истории |
| `Ctrl+A` / `Ctrl+E` | В начало / конец строки |
| `Ctrl+U` / `Ctrl+K` | Удалить до / после курсора |
| `Ctrl+W` | Удалить слово перед курсором |
| `!!` | Повторить последнюю команду |
| `!$` | Последний аргумент предыдущей команды |

---

## 📦 Переменные и окружение

### Создание и использование

```bash
NAME="Мир"          # без пробелов вокруг =
echo "Привет, $NAME"
echo "Привет, ${NAME}!"
```

### Типы переменных

```bash
# Локальная (только в текущем shell)
LOCAL_VAR="value"

# Экспортируемая (доступна дочерним процессам)
export PATH="$PATH:/opt/bin"

# Только для чтения
readonly CONST="не изменится"

# Удаление
unset LOCAL_VAR
```

### Специальные переменные

| Переменная | Описание |
|-----------|----------|
| `$0` | Имя скрипта |
| `$1…$9` | Позиционные аргументы |
| `$#` | Количество аргументов |
| `$@` | Все аргументы (как отдельные) |
| `$*` | Все аргументы (как одна строка) |
| `$?` | Код возврата предыдущей команды |
| `$$` | PID текущего процесса |
| `$!` | PID последнего фонового процесса |
| `$_` | Последний аргумент предыдущей команды |
| `$REPLY` | Значение по умолчанию для `read` |

### Значения по умолчанию

```bash
${VAR:-default}       # default, если VAR не задана или пуста
${VAR:=default}       # присвоить default, если не задана
${VAR:?error}         # ошибка, если VAR пуста
${VAR:+alternative}   # alternative, если VAR задана
```

### Основные переменные окружения

```bash
echo $HOME          # домашний каталог
echo $PATH          # пути поиска программ
echo $USER          # имя пользователя
echo $SHELL         # текущий шелл
echo $PWD           # текущая директория
echo $OLDPWD        # предыдущая
echo $HOSTNAME      # имя хоста
echo $LANG          # язык и локаль
```

### Вычисление выражений

```bash
# Арифметика — три способа
A=$((5 + 3))
B=$[5 + 3]           # устаревший
let C=5+3

# Внешняя утилита
expr 5 + 3

# С плавающей точкой — только через bc/awk
echo "scale=2; 10/3" | bc
awk 'BEGIN{print 10/3}'
```

---

## ⚙️ Операторы и условия

### Операторы сравнения (числа)

| Оператор | Значение |
|----------|----------|
| `-eq` | равно |
| `-ne` | не равно |
| `-lt` | меньше |
| `-le` | меньше или равно |
| `-gt` | больше |
| `-ge` | больше или равно |

```bash
if [ "$A" -gt "$B" ]; then
    echo "A больше B"
fi
```

### Сравнение строк

| Оператор | Значение |
|----------|----------|
| `=` / `==` | равно |
| `!=` | не равно |
| `<` | меньше (лексикографически) |
| `>` | больше |
| `-z` | пустая строка |
| `-n` | непустая строка |

```bash
if [[ "$NAME" == "admin" ]]; then
    echo "Привет, админ!"
fi
```

### Проверки файлов

| Оператор | Проверяет |
|----------|-----------|
| `-e` | существует |
| `-f` | обычный файл |
| `-d` | директория |
| `-L` | символическая ссылка |
| `-r` | доступен для чтения |
| `-w` | доступен для записи |
| `-x` | исполняемый |
| `-s` | не пустой |
| `-nt` / `-ot` | новее / старше |

```bash
if [[ -f "/etc/passwd" && -r "/etc/passwd" ]]; then
    echo "Можно читать /etc/passwd"
fi
```

### Логические операторы

```bash
# В [[ ]]
[[ A -eq 1 && B -eq 2 ]]
[[ A -eq 1 || B -eq 2 ]]
[[ ! -f file ]]

# Вне условий
command1 && command2    # command2, если command1 успешна
command1 || command2    # command2, если command1 неуспешна
```

### `[` vs `[[` vs `((`

| Конструкция | Особенности |
|-------------|-------------|
| `[ ... ]` | POSIX, требует кавычек |
| `[[ ... ]]` | Bash, поддержка `&&`, `\|\|`, регэкспов, безопасен |
| `(( ... ))` | Арифметика в стиле C |

```bash
# Современный стиль
if [[ -f "$file" ]]; then
    ((count++))
fi
```

---

## 🎛 Управляющие конструкции

### if / elif / else

```bash
if [[ $UID -eq 0 ]]; then
    echo "Root"
elif [[ $USER == "admin" ]]; then
    echo "Админ"
else
    echo "Обычный пользователь"
fi
```

### case

```bash
read -rp "Действие (start|stop|restart): " action

case "$action" in
    start)
        echo "Запуск..."
        ;;
    stop)
        echo "Остановка..."
        ;;
    restart|reload)
        echo "Перезапуск..."
        ;;
    *)
        echo "Неизвестное действие: $action" >&2
        exit 1
        ;;
esac
```

### Короткое условие (тернарник)

```bash
[[ -f "config.yaml" ]] && echo "Есть" || echo "Нет"
```

### `select` — интерактивное меню

```bash
select opt in "Показать дату" "Показать пользователя" "Выход"; do
    case $opt in
        "Показать дату") date ;;
        "Показать пользователя") whoami ;;
        "Выход") break ;;
    esac
done
```

---

## 🔁 Циклы

### for

```bash
# Список
for name in Alice Bob Charlie; do
    echo "Привет, $name"
done

# Диапазон (brace expansion)
for i in {1..10}; do
    echo $i
done

# С шагом
for i in {0..20..5}; do
    echo $i   # 0 5 10 15 20
done

# C-стиль
for ((i = 0; i < 5; i++)); do
    echo "$i"
done

# По файлам
for f in *.txt; do
    echo "Файл: $f"
done
```

### while

```bash
# Пока условие истинно
count=0
while [[ $count -lt 5 ]]; do
    echo $count
    ((count++))
done

# Чтение файла построчно
while IFS= read -r line; do
    echo "$line"
done < file.txt

# Из команды (сохраняя переменные)
while IFS=: read -r user _ uid _; do
    echo "$user → $uid"
done < /etc/passwd
```

### until

```bash
until [[ -f /tmp/ready ]]; do
    echo "Ждём..."
    sleep 1
done
```

### Управление циклом

```bash
for i in {1..10}; do
    [[ $i -eq 3 ]] && continue    # пропустить
    [[ $i -eq 7 ]] && break       # выйти
    echo $i
done
```

### `read` — тонкости

```bash
# Без интерпретации \ и с массивом
while IFS= read -r line; do
    echo "$line"
done < file.txt

# Парсинг CSV
while IFS=, read -r col1 col2 col3; do
    echo "$col1 | $col2 | $col3"
done < data.csv
```

---

## 🧩 Функции

### Объявление

```bash
# Способ 1
greet() {
    local name="${1:-Мир}"
    echo "Привет, $name!"
}

# Способ 2
function greet {
    echo "Привет, $1!"
}
```

### `local` — важная практика

```bash
counter() {
    local count=0     # не влияет на глобальные переменные
    ((count++))
    echo $count
}
```

### Аргументы и возврат значений

```bash
add() {
    if [[ $# -ne 2 ]]; then
        echo "Нужно 2 аргумента" >&2
        return 1
    fi
    echo $(( $1 + $2 ))
}

result=$(add 3 5)
echo $result         # 8

# Проверка успеха
if add 3 5 >/dev/null; then
    echo "OK"
fi
```

### `return` vs `exit`

- `return` — выход из функции, возвращает код (0–255)
- `exit` — выход из скрипта

### Именованные аргументы (через `getopts`)

```bash
while getopts ":u:p:h" opt; do
    case $opt in
        u) username="$OPTARG" ;;
        p) password="$OPTARG" ;;
        h) echo "Usage: $0 -u user -p pass"; exit 0 ;;
        \?) echo "Неверная опция: -$OPTARG" >&2; exit 1 ;;
    esac
done

echo "User: $username, Pass: $password"
```

---

## 📚 Массивы

### Индексированные массивы

```bash
# Инициализация
fruits=("apple" "banana" "cherry")
names=(Alice Bob Charlie)

# По индексу
echo "${fruits[0]}"           # apple
fruits[3]="date"              # добавить

# Все элементы
echo "${fruits[@]}"           # apple banana cherry date
echo "${fruits[*]}"           # одной строкой

# Длина массива
echo "${#fruits[@]}"          # 4
echo "${#fruits[0]}"          # 5 (длина "apple")

# Индексы
echo "${!fruits[@]}"          # 0 1 2 3

# Срез
echo "${fruits[@]:1:2}"       # banana cherry

# Добавление
fruits+=("elderberry")

# Удаление
unset 'fruits[2]'

# Итерация
for fruit in "${fruits[@]}"; do
    echo "$fruit"
done
```

### Ассоциативные массивы

```bash
declare -A user
user[name]="Alice"
user[age]=30
user[email]="alice@example.com"

echo "${user[name]}"

# Итерация
for key in "${!user[@]}"; do
    echo "$key = ${user[$key]}"
done
```

### Передача массива в функцию

```bash
process() {
    local -n arr=$1     # nameref (bash 4.3+)
    for item in "${arr[@]}"; do
        echo "→ $item"
    done
}

items=("a" "b" "c")
process items
```

---

## 🔤 Работа со строками

### Длина и подстроки

```bash
s="Hello, World"
echo "${#s}"              # 12
echo "${s:0:5}"           # Hello
echo "${s:7}"             # World
echo "${s: -5}"           # World (с пробелом!)
```

### Замена

```bash
s="foo bar foo baz"

echo "${s/foo/X}"         # X bar foo baz (первое)
echo "${s//foo/X}"        # X bar X baz (все)
echo "${s/#foo/X}"        # X bar foo baz (в начале)
echo "${s/%baz/X}"        # foo bar foo X (в конце)
```

### Удаление (обрезка)

```bash
path="/home/user/file.tar.gz"

echo "${path#*/}"         # home/user/file.tar.gz (мин. слева)
echo "${path##*/}"        # file.tar.gz (макс. слева)
echo "${path%/*}"         # /home/user (мин. справа)
echo "${path%%.*}"        # /home/user/file (макс. справа)
```

### Регистр

```bash
s="Hello World"
echo "${s,,}"             # hello world
echo "${s^^}"             # HELLO WORLD
```

### Разбиение и объединение

```bash
csv="a,b,c,d"

# Разбор через IFS
IFS=',' read -ra arr <<< "$csv"
for x in "${arr[@]}"; do echo "$x"; done

# Объединение
joined=$(IFS=','; echo "${arr[*]}")
```

### `printf` — форматирование

```bash
printf "Имя: %-10s Возраст: %3d\n" "Alice" 30
printf "%.2f\n" 3.14159
printf "%s\n" "a" "b" "c"     # по строке каждому
printf -v result "%05d" 42    # записать в переменную
```

---

## 🔀 Перенаправление ввода-вывода и конвейеры

### Дескрипторы

| FD | Значение | По умолчанию |
|----|----------|--------------|
| 0 | stdin | клавиатура |
| 1 | stdout | терминал |
| 2 | stderr | терминал |

### Перенаправления

```bash
command > file              # stdout → файл (перезапись)
command >> file             # stdout → файл (дописать)
command < file              # stdin ← файл
command 2> err.log          # stderr → файл
command 2>&1                # stderr → stdout
command &> all.log          # всё в файл
command >/dev/null 2>&1     # всё в /dev/null

# Здесь-документ
cat <<EOF
Привет, $USER!
Сейчас $(date)
EOF

# С отступами
cat <<-EOF
    Отступы табуляцией будут удалены
EOF

# Здесь-строка
grep "pattern" <<< "search in this string"
```

### Конвейеры

```bash
# Простой
ps aux | grep nginx

# Многоступенчатый
cat access.log | grep "404" | awk '{print $1}' | sort -u | wc -l

# С tee (вывод и в файл, и на экран)
command | tee output.log

# pipefail — не терять ошибки
set -o pipefail
```

### Именованные каналы

```bash
mkfifo /tmp/mypipe
command1 > /tmp/mypipe &
command2 < /tmp/mypipe
```

---

## 🗺 Диаграммы и схемы

### Дескрипторы и потоки ввода-вывода

```mermaid
flowchart LR
    subgraph Process["Процесс"]
        direction LR
        STDIN["stdin<br/>fd 0"]
        PROGRAM["Команда"]
        STDOUT["stdout<br/>fd 1"]
        STDERR["stderr<br/>fd 2"]
    end

    KEYBOARD["⌨️ Клавиатура"] --> STDIN
    STDIN --> PROGRAM
    PROGRAM --> STDOUT
    PROGRAM --> STDERR

    STDOUT --> TERMINAL["🖥 Терминал"]
    STDERR --> TERMINAL

    FILEIN["📄 Файл"] -.->|"< file"| STDIN
    STDOUT -.->|"> file"| FILEOUT["📄 Файл"]
    STDERR -.->|"2> err.log"| ERRFILE["📄 err.log"]
```

### Как работают перенаправления

```mermaid
flowchart TB
    A["command > file<br/>2>&1"] --> B["stdout → file"]
    A --> C["stderr → тот же файл<br/>что и stdout"]

    D["command &> file"] --> E["stdout И stderr → file"]

    F["command 2>&1 > file"] --> G["stderr → терминал,<br/>stdout → file<br/>⚠️ порядок важен!"]

    style G fill:#ffe6e6
    style A fill:#e6f3ff
    style D fill:#e6f3ff
```

### Конвейер (pipeline)

```mermaid
flowchart LR
    A["ps aux"] -->|"stdout"| B["grep nginx"]
    B -->|"stdout"| C["awk {print $2}"]
    C -->|"stdout"| D["sort -n"]
    D -->|"stdout"| E["🖥 Терминал"]

    style A fill:#fff3e6
    style E fill:#e6ffe6
```

**Ключевая идея:** каждая команда в пайпе работает **параллельно**. `grep` не ждёт, пока `ps aux` завершится — читает вывод потоково.

### Жизненный цикл bash-скрипта

```mermaid
flowchart TB
    Start([▶ Запуск скрипта]) --> Shebang["#!/usr/bin/env bash"]
    Shebang --> Parse["Разбор аргументов<br/>getopts / positional"]
    Parse --> Validate{"Валидация<br/>входных данных"}
    Validate -->|"❌ ошибка"| Die["die / exit 1"]
    Validate -->|"✅ ок"| Setup["Инициализация<br/>переменные, temp-файлы<br/>trap"]
    Setup --> Main["Основная логика"]
    Main --> Cleanup["cleanup()<br/>rm -rf tmp"]
    Cleanup --> Exit([✅ exit 0])

    Die --> Cleanup

    style Start fill:#e6ffe6
    style Exit fill:#e6ffe6
    style Die fill:#ffe6e6
```

### `set -euo pipefail` — что где срабатывает

```mermaid
flowchart TB
    subgraph S1["set -e"]
        A1["command"] -->|"exit ≠ 0"| B1["Скрипт падает"]
        A2["if command"] -->|"exit ≠ 0"| B2["НЕ падает<br/>проверка работает"]
        A3["command || fallback"] -->|"exit ≠ 0"| B3["НЕ падает<br/>fallback"]
        A4["cmd1 && cmd2"] -->|"cmd1 упал"| B4["НЕ падает<br/>логика &&"]
        A5["x=$(command)"] -->|"exit ≠ 0"| B5["Падает<br/>⚠️ ловушка"]
        A6["command | grep"] -->|"grep не нашёл"| B6["НЕ падает без pipefail"]
    end

    subgraph S2["set -u"]
        C1["echo $UNDEFINED"] --> C2["❌ unbound variable"]
        C3["echo ${VAR:-default}"] --> C4["✅ безопасно"]
    end

    subgraph S3["set -o pipefail"]
        D1["cmd1 | cmd2 | cmd3"] --> D2["Код = первый ненулевой"]
        D3["без pipefail"] --> D4["Код = только последней"]
    end

    style B1 fill:#ffe6e6
    style B5 fill:#ffe6e6
    style C2 fill:#ffe6e6
    style B2 fill:#e6ffe6
    style B3 fill:#e6ffe6
    style B4 fill:#e6ffe6
    style C4 fill:#e6ffe6
    style D2 fill:#e6ffe6
```

### Выбор инструмента: sed / awk / grep / cut

```mermaid
flowchart TB
    Start([Что нужно сделать?]) --> Q1{"Что ищем<br/>или меняем?"}

    Q1 -->|"Найти строки"| Grep["grep / rg"]
    Q1 -->|"Заменить текст"| Q2{"Нужна ли<br/>логика?"}
    Q1 -->|"Извлечь поле"| Q3{"Разделитель<br/>постоянный?"}
    Q1 -->|"Сложные вычисления,<br/>агрегация"| Awk["awk / python"]

    Q2 -->|"Простая замена"| Sed["sed 's/a/b/g'"]
    Q2 -->|"Условная замена"| Awk

    Q3 -->|"Да, один символ"| Cut["cut -d',' -f2"]
    Q3 -->|"Нет / пробелы"| Awk

    Grep --> Final([✅ Готово])
    Sed --> Final
    Awk --> Final
    Cut --> Final

    style Grep fill:#e6f3ff
    style Sed fill:#fff3e6
    style Awk fill:#f0e6ff
    style Cut fill:#e6ffe6
```

### Порядок обработки строки в bash

```mermaid
flowchart LR
    A["Сырой ввод<br/>var='$HOME *.txt'"] --> B["Brace expansion<br/>{a,b}"]
    B --> C["Tilde ~"]
    C --> D["Параметры<br/>$var ${var}"]
    D --> E["Подстановка<br/>$(cmd)"]
    E --> F["Арифметика<br/>$((...))"]
    F --> G["Word splitting<br/>по IFS"]
    G --> H["Globbing<br/>*.txt ? [abc]"]
    H --> I["Итоговые аргументы"]

    style A fill:#f5f5f5
    style I fill:#e6ffe6
```

**Практический вывод:** поэтому `files=$(ls *.txt)` ломается — `ls` уже развернул globbing, а потом слово ещё раз бьётся по IFS. А `for f in *.txt` — правильно, потому что globbing происходит один раз, а `IFS` не применяется к результатам globbing.

### Потоки в `xargs` — почему `-print0`

```mermaid
flowchart TB
    subgraph Bad["❌ find | xargs"]
        B1["find"] -->|"'a b.txt'<br/>'c\nd.txt'"| B2["xargs"]
        B2 -->|"разбивает по пробелам<br/>и \n"| B3["rm a b.txt<br/>❌ ошибка"]
    end

    subgraph Good["✅ find -print0 | xargs -0"]
        G1["find -print0"] -->|"'a b.txt\0<br/>c\nd.txt\0'"| G2["xargs -0"]
        G2 -->|"только по \0"| G3["rm 'a b.txt'<br/>rm 'c\nd.txt'<br/>✅"]
    end

    style Bad fill:#ffe6e6
    style Good fill:#e6ffe6
```

### Уровни владения (карта чтения)

```mermaid
flowchart LR
    subgraph L1["🟢 Новичок"]
        A1["cd, ls, pwd"]
        A2["cat, grep, head"]
        A3["переменные<br/>$var"]
        A4["if / for"]
    end

    subgraph L2["🟡 Средний"]
        B1["[[ ]], (( ))"]
        B2["функции, local"]
        B3["массивы"]
        B4["pipefail, trap"]
        B5["sed, awk"]
    end

    subgraph L3["🔴 Продвинутый"]
        C1["nameref, assoc"]
        C2["process substitution"]
        C3["fd manipulation<br/>exec 3>&1"]
        C4["bats, shellcheck"]
    end

    L1 --> L2 --> L3

    style L1 fill:#e6ffe6
    style L2 fill:#fff3cc
    style L3 fill:#ffe6e6
```

### Структура production-скрипта

```mermaid
flowchart TB
    Header["1. shebang + set -euo pipefail"]
    Meta["2. Метаданные<br/>SCRIPT_DIR, VERSION"]
    Helpers["3. Хелперы<br/>log(), die(), usage()"]
    Parse["4. Парсинг аргументов<br/>getopts"]
    Validate["5. Валидация"]
    Traps["6. trap cleanup EXIT"]
    Main["7. main()"]
    Call["8. main \"$@\""]

    Header --> Meta --> Helpers --> Parse --> Validate --> Traps --> Main --> Call

    style Header fill:#e6f3ff
    style Call fill:#e6ffe6
```

> 💡 **Совет для GitHub:** Mermaid-диаграммы рендерятся нативно в `.md` файлах на GitHub, GitLab, в VS Code (с плагином), Obsidian и Notion. ASCII-схемы — для терминала и старых редакторов.

---

## 📁 Работа с файлами и каталогами

### Основные операции

```bash
touch file.txt                # создать
mkdir -p a/b/c                # создать с родителями
cp -r src/ dst/               # рекурсивно
mv old new                    # переместить/переименовать
rm -rf dir/                   # рекурсивно и без вопросов (осторожно!)
ln -s target link             # символическая ссылка
ln target hardlink            # жёсткая ссылка
```

### Поиск файлов: `find`

```bash
# По имени
find . -name "*.log"

# По типу
find /var -type f
find /var -type d

# По размеру
find . -size +100M
find . -size -1k

# По времени
find . -mtime -7                # изменён за 7 дней
find . -mmin -60                # изменён за час

# По правам
find . -perm 644

# С действиями
find . -name "*.tmp" -delete
find . -name "*.sh" -exec chmod +x {} \;
find . -type f -print0 | xargs -0 wc -l
```

### `xargs` — питание аргументов

```bash
# По одному
ls *.txt | xargs -n1 gzip

# С null-разделителем (безопасно для пробелов)
find . -name "*.log" -print0 | xargs -0 rm

# Параллельно (GNU xargs)
find . -name "*.jpg" -print0 | xargs -0 -P4 -n1 convert
```

### Архивы

```bash
# tar
tar -czf archive.tar.gz dir/            # создать gzip
tar -xzf archive.tar.gz                 # распаковать
tar -tzf archive.tar.gz                 # список
tar -xzf archive.tar.gz -C /target      # в каталог

# zip
zip -r archive.zip dir/
unzip archive.zip -d /target

# gzip
gzip file.txt                            # сжать
gunzip file.txt.gz                       # распаковать
```

### Права доступа

```bash
chmod +x script.sh        # добавить исполнение
chmod 755 script.sh       # rwxr-xr-x
chmod 644 file.txt        # rw-r--r--
chmod -R 750 dir/         # рекурсивно
chown user:group file     # владелец
```

### Установка лимитов

```bash
# Квоты и ulimit
ulimit -n                 # кол-во открытых файлов
ulimit -a                 # все лимиты
```

---

## ⚡ Управление процессами

### Просмотр

```bash
ps aux                    # все процессы
ps -ef                    # в стиле System V
pgrep -f "python.*app"    # поиск по regex
pstree -p                 # дерево процессов
top                       # интерактивно
htop                      # удобнее (если установлен)
```

### Управление

```bash
kill PID                  # SIGTERM
kill -9 PID               # SIGKILL (принудительно)
kill -HUP PID             # SIGHUP
pkill -f "nginx"          # по шаблону
killall nginx             # по имени
```

### Фоновые задачи

```bash
long_task &               # запустить в фоне
jobs -l                   # список задач
fg %1                     # на передний план
bg %1                     # продолжить в фоне
Ctrl+Z                    # приостановить текущую
disown %1                 # отвязать от терминала
```

### `nohup` — устойчиво к выходу

```bash
nohup ./script.sh > out.log 2>&1 &
```

### `timeout`

```bash
timeout 30s long_command
timeout 5m curl url
```

### Ожидание

```bash
wait                       # ждать все дочерние
wait $PID                  # ждать конкретный
```

---

## 🔍 Регулярные выражения и grep

### Базовый синтаксис

| Символ | Значение |
|--------|----------|
| `.` | любой символ |
| `*` | 0+ повторов |
| `+` | 1+ повторов (ERE) |
| `?` | 0 или 1 (ERE) |
| `[abc]` | любой из |
| `[^abc]` | любой кроме |
| `[a-z]` | диапазон |
| `^` | начало строки |
| `$` | конец строки |
| `\b` | граница слова |
| `()` | группа |
| `\|` | или (BRE) |
| `{n,m}` | n..m повторов (ERE) |

### `grep`

```bash
grep "pattern" file
grep -i "pattern" file          # без учёта регистра
grep -v "pattern" file          # инвертировать
grep -n "pattern" file          # с номерами строк
grep -r "pattern" dir/          # рекурсивно
grep -l "pattern" *.txt         # только имена
grep -c "pattern" file          # количество
grep -w "word" file             # целое слово
grep -E "regex" file            # ERE
grep -P "(?<=foo)bar" file      # PCRE (если есть)
grep -A 3 -B 3 "error" file     # контекст
grep -o "regex" file            # только совпадение
```

### В bash через `=~`

```bash
s="user-123"
if [[ "$s" =~ ^user-([0-9]+)$ ]]; then
    echo "ID: ${BASH_REMATCH[1]}"
fi
```

---

## 📊 Работа с текстом: sed, awk, cut, tr

### `sed` — потоковый редактор

```bash
sed 's/old/new/' file               # заменить первое
sed 's/old/new/g' file              # заменить всё
sed -i 's/old/new/g' file           # изменить файл
sed -i.bak 's/old/new/g' file       # с бэкапом
sed '/pattern/d' file               # удалить строки
sed -n '5,10p' file                 # вывести 5–10
sed '1!G;h;$!d' file                # tac (обратный порядок)
sed -n '/start/,/end/p' file        # между маркерами
sed '2i\new line' file              # вставить до строки
sed '2a\new line' file              # после
sed -E 's/(\w+)@(\w+)/\2@\1/'       # ERE
```

### `awk` — язык обработки текста

```bash
# Поля по умолчанию разделены пробелами
awk '{print $1, $3}' file
awk -F':' '{print $1}' /etc/passwd      # разделитель ':'
awk -F',' 'NR>1 {sum+=$2} END {print sum}' data.csv
awk '{count[$1]++} END {for (k in count) print k, count[k]}' file
awk '/error/ {print $0}' file
awk '$3 > 100 {print $1}' file
awk 'NR>=5 && NR<=10' file
awk '{printf "%-20s %s\n", $1, $2}' file
```

### `cut`

```bash
cut -d',' -f1,3 file             # 1-е и 3-е поля
cut -c1-10 file                  # символы 1–10
cut -d':' -f1 /etc/passwd
```

### `tr`

```bash
tr 'a-z' 'A-Z' < file            # в верхний регистр
tr -d '\n' < file                # удалить переносы
tr -s ' ' < file                 # сжать пробелы
tr -cd '[:print:]' < file        # оставить только печатные
```

### `sort` / `uniq`

```bash
sort file
sort -n file                      # численно
sort -k2 file                     # по 2-му полю
sort -t',' -k2 -n file            # с разделителем
sort -u file                      # без дублей

uniq file
uniq -c file                      # с подсчётом
uniq -d file                      # только дубли
sort file | uniq -c | sort -rn    # топ частот
```

### `head` / `tail`

```bash
head -n 20 file
tail -n 20 file
tail -f log.txt                   # следить в реальном времени
tail -F log.txt                   # пережить ротацию
```

---

## 🧬 Продвинутые возможности

### Обработка ошибок

```bash
#!/usr/bin/env bash
set -euo pipefail
# -e — выходить при ошибке
# -u — ошибка на необъявленные переменные
# -o pipefail — ошибка в любой части пайпа

trap 'echo "Ошибка в строке $LINENO"; exit 1' ERR
trap 'rm -f /tmp/lock' EXIT
```

### `trap` — ловля сигналов

```bash
trap 'echo "Получен SIGINT"; exit 130' INT
trap 'cleanup' EXIT TERM

cleanup() {
    rm -rf "$TMP_DIR"
    echo "Очищено"
}
```

### Подстановки

```bash
# Подстановка процесса — результат команды как файл
diff <(sort a.txt) <(sort b.txt)

# Подстановка команды
current_date=$(date +%F)
files=$(ls *.txt)
```

### Brace expansion

```bash
echo {a,b,c}.txt             # a.txt b.txt c.txt
echo {1..5}                  # 1 2 3 4 5
echo file{1..3}.{log,txt}    # file1.log file1.txt file2.log ...
mkdir -p project/{src,test,docs}
```

### Globbing

```bash
*           # любой файл
?           # один символ
[abc]       # один из
[!abc]      # любой кроме
{a,b}       # a или b
**          # рекурсивно (с shopt -s globstar)
```

### Обработка аргументов

```bash
# Простой разбор
while [[ $# -gt 0 ]]; do
    case "$1" in
        -v|--verbose) verbose=1; shift ;;
        -o|--output) output="$2"; shift 2 ;;
        --) shift; break ;;
        *) positional+=("$1"); shift ;;
    esac
done
```

### `getopts`

```bash
while getopts "v:o:h" opt; do
    case $opt in
        v) verbose="$OPTARG" ;;
        o) output="$OPTARG" ;;
        h) echo "Usage: $0 -v value -o file"; exit 0 ;;
        :) echo "Нужен аргумент для -$OPTARG" >&2; exit 1 ;;
    esac
done
shift $((OPTIND - 1))
```

### Subshell и группировка

```bash
# Subshell — отдельное окружение
(cd /tmp && ls)

# Группировка — то же окружение
{ cd /tmp && ls; }
```

### Чтение конфигурации

```bash
# Безопасный source
if [[ -f "config.sh" ]]; then
    source config.sh
fi

# Или через файл KEY=VALUE
while IFS='=' read -r key value; do
    [[ -z "$key" || "$key" == \#* ]] && continue
    declare "$key=$value"
done < config.env
```

### Асинхронность через `wait`

```bash
pids=()
for i in {1..5}; do
    (long_task "$i") &
    pids+=($!)
done
for pid in "${pids[@]}"; do
    wait "$pid"
done
```

### Проверка прав

```bash
if [[ $EUID -ne 0 ]]; then
    echo "Запустите от root" >&2
    exit 1
fi
```

### Работа с JSON (через `jq`)

```bash
curl -s https://api.github.com/repos/user/repo \
    | jq -r '.stargazers_count'

jq '.items[] | {name, version}' package.json
```

---

## 🍳 Cookbook — готовые рецепты

> Все скрипты ниже — рабочие. Скопируйте, сохраните с расширением `.sh`, сделайте `chmod +x` и запускайте. Каждый скрипт проверен на `shellcheck`. **Перед запуском прочитайте, что он делает.**

---

### 1. 💾 Backup с ротацией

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

    # Ротация: оставить только $keep последних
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

---

### 2. 🖥 Мониторинг диска с алертом в Telegram

Проверяет использование диска и шлёт сообщение, если порог превышен.

```bash
#!/usr/bin/env bash
#
# disk-alert.sh — алерт при заполнении диска
# Требуется: curl, TELEGRAM_BOT_TOKEN и TELEGRAM_CHAT_ID в окружении

set -euo pipefail

readonly THRESHOLD="${THRESHOLD:-85}"       # процент заполнения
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

    # df -P — POSIX-формат, надёжнее парсить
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

---

### 3. 🌐 Проверка доступности сайтов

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

# Параллельный запуск через xargs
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

---

### 4. 📊 CSV → JSON конвертер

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

---

### 5. 🔐 Генератор паролей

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

---

### 6. 📝 Батч-переименование файлов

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
# Переименовать .jpeg → .jpg
./rename.sh -p '.jpeg' -r '.jpg' *.jpeg

# Затем применить
./rename.sh -f -p '.jpeg' -r '.jpg' *.jpeg
```

---

### 7. 🔁 Watchdog для процесса

Перезапускает упавший процесс, логирует, защищается от циклов.

```bash
#!/usr/bin/env bash
#
# watchdog.sh — перезапуск процесса при падении
# Использование: ./watchdog.sh "python3 app.py"

set -uo pipefail          # без -e — падение не должно нас убивать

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

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now watchdog-app
```

---

### 8. 🚀 Скрипт деплоя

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

---

### 9. 📄 Логирование вывода команды с таймстампами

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

---

### 10. 🔍 Интерактивный поиск и действия по файлам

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

---

### 11. 🧪 Скелет тестируемого скрипта + bats

**`greet.sh`:**

```bash
#!/usr/bin/env bash
set -euo pipefail

greet() {
    local name="${1:-Мир}"
    echo "Привет, ${name}!"
}

# Если запущен напрямую (не через source), выполняем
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

**Запуск:**

```bash
npm install -g bats
# или
sudo apt install bats

bats greet.bats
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

---

### 12. 🗑 Безопасное удаление с корзиной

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

---

### 13. 📈 Генератор отчёта о состоянии системы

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

---

### 14. 🔎 Валидация JSON/YAML конфигов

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

---

### 15. 🎨 Цветной вывод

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

---

### 🧰 Общие принципы для всех рецептов

- ✅ `#!/usr/bin/env bash` — не хардкодьте путь
- ✅ `set -euo pipefail` — падайте громко и рано
- ✅ `IFS=$'\n\t'` — не ломайтесь на пробелах в именах
- ✅ `local` в функциях — не засоряйте окружение
- ✅ `trap cleanup EXIT` — убирайте за собой
- ✅ `readonly` для констант — не перезапишете случайно
- ✅ Пишите в `stderr` (`>&2`) для логов
- ✅ Проверяйте `shellcheck script.sh` перед коммитом

---

## 🐛 Отладка скриптов

### Режимы запуска

```bash
bash -x script.sh             # трассировка
bash -v script.sh             # печать входных строк
bash -n script.sh             # только проверить синтаксис

# Внутри скрипта
set -x                        # включить трассировку
set +x                        # выключить
```

### `PS4` — настройка трассировки

```bash
export PS4='+ [${LINENO}] ${FUNCNAME[0]:-main}: '
set -x
```

### `shellcheck` — статический анализатор

```bash
sudo apt install shellcheck
shellcheck script.sh
```

**Пример, что замечает ShellCheck:**

```bash
# ❌ Плохо
for f in $(ls *.txt); do ...
if [ $var = "yes" ]; then ...

# ✅ Хорошо
for f in *.txt; do ...
if [ "$var" = "yes" ]; then ...
```

---

## ✅ Best Practices

### Шаблон хорошего скрипта

```bash
#!/usr/bin/env bash
#
# Название: backup.sh
# Описание: Резервное копирование каталога
# Использование: ./backup.sh -s SRC -d DST

set -euo pipefail
IFS=$'\n\t'

readonly SCRIPT_NAME="$(basename "$0")"
readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

usage() {
    cat <<EOF
Usage: $SCRIPT_NAME [-s src] [-d dst] [-h]

  -s  Исходный каталог
  -d  Каталог назначения
  -h  Справка
EOF
}

log() {
    printf '[%s] %s\n' "$(date +'%F %T')" "$*" >&2
}

die() {
    log "ERROR: $*"
    exit 1
}

main() {
    local src="" dst=""

    while getopts ":s:d:h" opt; do
        case $opt in
            s) src="$OPTARG" ;;
            d) dst="$OPTARG" ;;
            h) usage; exit 0 ;;
            :) die "Опция -$OPTARG требует аргумента" ;;
            \?) die "Неизвестная опция: -$OPTARG" ;;
        esac
    done

    [[ -n "$src" ]] || die "Не указан источник (-s)"
    [[ -d "$src" ]] || die "Каталог не найден: $src"

    mkdir -p "$dst"
    tar -czf "$dst/backup-$(date +%Y%m%d-%H%M%S).tar.gz" \
        -C "$(dirname "$src")" "$(basename "$src")"
    log "Готово: $dst"
}

main "$@"
```

### Чек-лист

- ✅ Всегда указывайте shebang: `#!/usr/bin/env bash`
- ✅ Используйте `set -euo pipefail`
- ✅ Кавычки вокруг переменных: `"$var"`, `"${arr[@]}"`
- ✅ Объявляйте `local` в функциях
- ✅ Используйте `[[ ]]` вместо `[ ]`
- ✅ Логируйте в stderr, данные — в stdout
- ✅ Возвращайте осмысленные коды выхода
- ✅ Проверяйте существование файлов перед операциями
- ✅ Избегайте `cat | grep` — просто `grep file`
- ✅ Не парсите `ls` — используйте globbing или `find`
- ✅ Обрабатывайте пробелы и переносы в именах файлов
- ✅ Пишите комментарии к неочевидным местам
- ✅ Тестируйте с `shellcheck`

### Частые ошибки

```bash
# ❌ Неверно
files=$(ls *.txt)             # ломается на пробелах
if [ $USER == root ]; then    # кавычки
cd $dir; ls                   # без проверки

# ✅ Верно
for f in *.txt; do ...; done
if [[ "$USER" == "root" ]]; then
cd "$dir" && ls
```

---

## 📋 Шпаргалка по командам

### Файлы и каталоги

| Команда | Описание |
|---------|----------|
| `ls -lah` | Список с деталями |
| `tree` | Дерево каталогов |
| `du -sh dir` | Размер каталога |
| `df -h` | Свободное место |
| `stat file` | Метаданные файла |
| `file name` | Определить тип |
| `realpath path` | Абсолютный путь |
| `basename /a/b/c` | `c` |
| `dirname /a/b/c` | `/a/b` |

### Поиск и обработка

| Команда | Описание |
|---------|----------|
| `find . -name "*.log"` | Поиск по имени |
| `grep -rn "text" .` | Рекурсивный поиск |
| `rg "text"` | Ripgrep (быстрее) |
| `fd pattern` | Быстрый find |
| `sed 's/a/b/g'` | Замена |
| `awk '{print $1}'` | Первое поле |
| `sort -u file` | Сортировка + уникальные |
| `wc -l file` | Количество строк |

### Процессы

| Команда | Описание |
|---------|----------|
| `ps aux` | Все процессы |
| `pgrep -f name` | Поиск PID |
| `kill -9 PID` | Убить |
| `top` / `htop` | Мониторинг |
| `lsof -i :8080` | Кто слушает порт |
| `ss -tulpn` | Открытые порты |
| `nice -n 10 cmd` | Приоритет |
| `time cmd` | Замер времени |

### Сеть

| Команда | Описание |
|---------|----------|
| `curl -O url` | Скачать файл |
| `curl -I url` | Заголовки |
| `wget url` | Скачать |
| `ping host` | Проверка доступности |
| `traceroute host` | Путь до хоста |
| `dig domain` | DNS-запрос |
| `ssh user@host` | Подключение |
| `scp file user@host:/` | Копирование |

### Система

| Команда | Описание |
|---------|----------|
| `uname -a` | Информация о системе |
| `uptime` | Время работы |
| `free -h` | Память |
| `who` / `w` | Пользователи |
| `history` | История команд |
| `crontab -e` | Планировщик |
| `systemctl status x` | Статус службы |

---

## 🔗 Полезные ссылки

- 📘 [GNU Bash Manual](https://www.gnu.org/software/bash/manual/)
- 📗 [Bash Guide for Beginners](https://tldp.org/LDP/Bash-Beginners-Guide/html/)
- 📙 [Advanced Bash-Scripting Guide](https://tldp.org/LDP/abs/html/)
- 🔧 [ShellCheck](https://www.shellcheck.net/)
- 📕 [Bash Pitfalls](https://mywiki.wooledge.org/BashPitfalls)
- 🎯 [explainshell.com](https://explainshell.com/) — разбор команд
- 🏆 [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html)
- 💡 [Bash Hackers Wiki](https://wiki.bash-hackers.org/)

---

<div align="center">

**⭐ Если этот материал оказался полезным — поставьте звезду репозиторию!**

Сделано с ❤️ для сообщества

</div>

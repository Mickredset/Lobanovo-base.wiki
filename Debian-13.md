## Подробная инструкция по настройке запуска Python‑скриптов в Debian 13

### 1. Предварительная проверка системы

Откройте терминал (`Ctrl + Alt + T`) и выполните:

```bash
lsb_release -a
```
Убедитесь, что отображается версия Debian 13 (или кодовое имя Trixie).

### 2. Обновление системы

Перед установкой ПО обновите репозитории и пакеты:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt full-upgrade -y
```

### 3. Установка Python 3

В Debian 13 Python 3 обычно предустановлен. Проверьте:

```bash
python3 --version
```

Если не установлен, выполните:

```bash
sudo apt install python3 -y
```

Дополнительно установите:
- `python3-dev` — заголовки и статическая библиотека для сборки модулей Python;
- `python3-pip` — менеджер пакетов;
- `build-essential` — инструменты для компиляции.

Команда:
```bash
sudo apt install python3-dev python3-pip build-essential -y
```

### 4. Проверка pip

Убедитесь, что pip работает:

```bash
pip3 --version
```

Обновите pip до последней версии:

```bash
sudo pip3 install --upgrade pip
```

### 5. Создание и запуск первого скрипта

#### Шаг 1. Создайте директорию для проектов

```bash
mkdir ~/python_projects
cd ~/python_projects
```

#### Шаг 2. Создайте скрипт

Используйте текстовый редактор (например, `nano`):

```bash
nano hello.py
```

Вставьте код:

```python
#!/usr/bin/env python3
print("Hello from Debian 13!")
print(f"Python version: {python3 --version}")
```

Сохраните файл:
- `Ctrl + O` → Enter (запись);
- `Ctrl + X` (выход).

#### Шаг 3. Сделайте скрипт исполняемым

```bash
chmod +x hello.py
```

#### Шаг 4. Запустите скрипт

**Вариант 1** (через интерпретатор):

```bash
python3 hello.py
```

**Вариант 2** (как исполняемый файл):

```bash
./hello.py
```

### 6. Настройка виртуальных окружений

Для изоляции зависимостей используйте `venv`.

#### Создание окружения

```bash
python3 -m venv myproject_env
```

#### Активация окружения

```bash
source myproject_env/bin/activate
```

После активации в начале строки терминала появится `(myproject_env)`.

#### Установка пакетов в окружение

```bash
pip install requests numpy
```

#### Деактивация окружения

```bash
deactivate
```

### 7. Управление пакетами

#### Установка пакета

```bash
pip3 install имя_пакета
```

Пример:
```bash
pip3 install requests
```

#### Список установленных пакетов

```bash
pip3 list
```

#### Удаление пакета

```bash
pip3 uninstall имя_пакета
```

#### Сохранение зависимостей

Создайте файл `requirements.txt`:

```bash
pip3 freeze > requirements.txt
```

Установите зависимости из файла:

```bash
pip3 install -r requirements.txt
```

### 8. Настройка PATH (при необходимости)

Если Python не находится в PATH, добавьте в `~/.bashrc`:

```bash
echo 'export PATH="$PATH:/usr/bin"' >> ~/.bashrc
source ~/.bashrc
```

### 9. Проверка путей

Убедитесь, что интерпретатор найден:

```bash
which python3
which pip3
```

Ожидаемый вывод:
```
/usr/bin/python3
/usr/bin/pip3
```

### 10. Дополнительные рекомендации

#### Установка IDLE (IDE для Python)

```bash
sudo apt install idle3 -y
```

Запустите:
```bash
idle3
```

#### Проверка архитектуры Python

```bash
python3 -c "import platform; print(platform.architecture())"
```

#### Обновление системных пакетов Python

Периодически обновляйте:

```bash
sudo apt update
sudo apt upgrade python3 python3-pip -y
```

### 11. Устранение типичных проблем

#### Ошибка: «python3: command not found»

Убедитесь, что Python установлен:

```bash
sudo apt install python3
```

#### Ошибка прав доступа

Если скрипт не запускается:

```bash
chmod +x скрипт.py
```

#### Конфликт версий pip

Используйте `pip3` вместо `pip`:

```bash
pip3 install пакет
```

### Итог

Теперь у вас:
- Установлен Python 3 с pip;
- Настроены виртуальные окружения;
- Есть рабочий скрипт `hello.py`;
- Знание базовых команд для управления пакетами.

Вы можете:
1. Запускать скрипты через `python3 скрипт.py`.
2. Делать скрипты исполняемыми (`chmod +x`).
3. Изолировать зависимости в виртуальных окружениях.
4. Управлять пакетами через pip.
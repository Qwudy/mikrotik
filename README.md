# Управление сетью как кодом (Network as Code) с Git и Ansible

Проект автоматизирует настройку, аудит расхождений и резервное копирование двух виртуальных маршрутизаторов **MikroTik CHR** в изолированной виртуальной сети (`192.168.56.0/24`).

## Структура проекта

```text
mikrotik-nac/
├── ansible.cfg              # Конфигурация Ansible
├── inventory.ini            # Инвентарный файл узлов (без открытых паролей)
├── .gitignore               # Исключение локальных бэкапов и секретов
├── group_vars/
│   └── mikrotik.yml         # Общие эталонные параметры (DNS, NTP)
├── host_vars/
│   ├── router1.yml          # Эталонные параметры router1 (CHR-Core-01)
│   └── router2.yml          # Эталонные параметры router2 (CHR-Edge-02)
├── playbooks/
│   ├── configure.yml        # Применение эталонных настроек (поддержка --check)
│   ├── audit.yml            # Сравнение фактических параметров с эталоном
│   └── backup.yml           # Резервное копирование конфигураций (.rsc)
├── backups/                 # Каталог для локальных резервных копий
└── README.md                # Документация проекта
```

## Подготовка к запуску

1. Установите Ansible и коллекцию модулей для MikroTik RouterOS:
   ```bash
   sudo apt update && sudo apt install -y ansible
   ansible-galaxy collection install community.routeros
   ```

2. Передайте пароль подключения к маршрутизаторам через переменную окружения (без сохранения в Git):
   ```bash
   export ANSIBLE_PASSWORD="Ваш_пароль_роутеров"
   ```

## Основные команды

### 1. Резервное копирование конфигураций
Сохраняет экспорт настроек (`.rsc`) обоих маршрутизаторов в папку `backups/`:
```bash
ansible-playbook playbooks/backup.yml
```

### 2. Проверка конфигурации без внесения изменений (Dry-Run)
Проверяет синтаксис и планируемые задачи без изменения настроек устройств:
```bash
ansible-playbook playbooks/configure.yml --check
```

### 3. Аудит и поиск расхождений (эталон vs факт)
Считывает текущие значения Identity, DNS и NTP с маршрутизаторов, сравнивает их с YAML-файлами и выводит отчёт по каждому устройству:
```bash
ansible-playbook playbooks/audit.yml
```

### 4. Применение эталонной конфигурации
Приводит настройки обоих маршрутизаторов к эталонному состоянию из Git:
```bash
ansible-playbook playbooks/configure.yml
```

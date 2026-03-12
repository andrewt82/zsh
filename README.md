# Universal zsh Ansible playbook

В репозитории есть готовый playbook и роль для установки `zsh` и `zsh-autosuggestions` на:

- `RHEL`
- `Debian`
- `Arch Linux`
- `Void Linux`

Роль меняет shell только для пользователей, которых задаем через переменную `zsh_users`.
Плагин `zsh-autosuggestions` можно ставить либо через `git`, либо через системные пакеты.

## Структура

- `playbook.yml` - основной playbook
- `inventory.ini` - пример inventory
- `host_vars/` - настройки отдельно для каждого хоста
- `roles/zsh_shell` - роль установки и настройки `zsh`

## Быстрый старт

1. Указать хосты в `inventory.ini`.
2. Создать или отредактировать файл для каждого хоста в `host_vars/`, например `host_vars/host1.yml`.
3. Запуск:

```bash
ansible-playbook -i inventory.ini playbook.yml
```

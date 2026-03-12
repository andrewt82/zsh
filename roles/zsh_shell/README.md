# zsh_shell

Роль ставит `zsh` на хосты с `RHEL`, `Debian`, `Arch Linux` и `Void Linux`, устанавливает `zsh-autosuggestions`, а затем делает `zsh` login shell для выбранных пользователей.

## Переменные

```yaml
zsh_users:
  - root
  - deploy

zsh_fail_on_missing_users: true
zsh_install_autosuggestions: true
zsh_autosuggestions_install_method: git
```

- `zsh_users`: список существующих пользователей, для которых нужно поменять shell.
- `zsh_fail_on_missing_users`: если `true`, роль завершится ошибкой, когда хотя бы один пользователь отсутствует на хосте. Если `false`, отсутствующие пользователи будут просто пропущены.
- `zsh_install_autosuggestions`: включает или отключает установку плагина `zsh-autosuggestions`.
- `zsh_autosuggestions_install_method`: способ установки плагина, `git` или `package`.
- `zsh_autosuggestions_git_path`: путь, куда будет клонирован плагин в `git`-режиме.
- `zsh_autosuggestions_package_map`: пакет и путь к файлу плагина для `package`-режима.

## Режимы установки плагина

### `git`

Роль:
- ставит `git`;
- клонирует `zsh-autosuggestions` из GitHub;
- использует единый путь на всех системах.

### `package`

Роль:
- ставит системный пакет `zsh-autosuggestions`;
- использует путь к плагину из `zsh_autosuggestions_package_map`.

Если на вашей системе пакет называется иначе или файл плагина лежит в другом месте, просто переопределите соответствующий элемент `zsh_autosuggestions_package_map`.

## Пример запуска

```bash
ansible-playbook -i inventory.ini playbook.yml
```

## Пример c `host_vars`

Если вы хотите задавать настройки отдельно для каждого сервера, создайте файлы вида:

- `host_vars/host1.yml`
- `host_vars/host2.yml`

Пример:

```yaml
zsh_users:
  - root
  - deploy

zsh_fail_on_missing_users: true
zsh_autosuggestions_install_method: git
```

## Что делает роль

1. Проверяет, что на хосте используется поддерживаемый пакетный менеджер: `apt`, `dnf`, `yum`, `pacman` или `xbps`.
2. Устанавливает пакет `zsh`.
3. Устанавливает `zsh-autosuggestions` через `git` или системный пакет, в зависимости от `zsh_autosuggestions_install_method`.
4. Определяет реальный путь к бинарнику `zsh`.
5. Проверяет наличие пользователей из `zsh_users`.
6. Меняет login shell только у существующих пользователей.
7. Добавляет в пользовательский `.zshrc` базовую zsh-конфигурацию с prompt, функциями `git_branch` и `virtualenv_prompt`, а также `EDITOR`.
8. Отдельным блоком подключает `zsh-autosuggestions`, если `zsh_install_autosuggestions: true`.

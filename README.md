# Ansible Role: `lighthouse-role`

[![GitHub tag](https://img.shields.io/github/v/tag/Dmitriy-py/lighthouse-role?sort=semver&color=blue)](https://github.com/Dmitriy-py/lighthouse-role/releases)

Устанавливает и конфигурирует **LightHouse** — легковесный веб-интерфейс для мониторинга ClickHouse.

Роль выполняет следующие задачи:
1.  Установка необходимых компонентов (Nginx, PHP-FPM, Git).
2.  Клонирование исходного кода LightHouse.
3.  Настройка виртуального хоста Nginx для обслуживания приложения.
4.  Конфигурация параметров подключения LightHouse к ClickHouse.

## Зависимости (Dependencies)

*   PHP-FPM (устанавливается ролью)
*   Nginx (устанавливается ролью)
*   ClickHouse (должен быть доступен по сети)

## Переменные Роли (Role Variables)

Настройка подключения LightHouse к ClickHouse и расположения файлов.

| Имя Переменной | Тип | Значение по умолчанию | Описание |
| :--- | :--- | :--- | :--- |
| `lighthouse_web_root` | String | `/var/www/lighthouse` | Локальный путь, куда будет клонирован репозиторий LightHouse и откуда Nginx будет обслуживать файлы. |
| `lighthouse_ch_host` | String | `127.0.0.1` | **IP-адрес или FQDN сервера ClickHouse**, к которому LightHouse будет подключаться для выполнения запросов. |
| `lighthouse_ch_port` | Integer | `8123` | **Порт ClickHouse (HTTP API)**. LightHouse использует его для подключения. |
| `lighthouse_ch_user` | String | `default` | Пользователь ClickHouse для LightHouse. |
| `lighthouse_ch_password` | String | `""` | Пароль пользователя ClickHouse. |

---

## Пример использования (Example Usage)

Пример использования в главном плейбуке (`site.yml`):

```yaml
---
- name: Setup LightHouse Web UI
  hosts: ui_server
  become: yes
  
  roles:
    - role: lighthouse
      lighthouse_ch_host: "10.10.1.100" 
      lighthouse_ch_port: 8123
      lighthouse_ch_user: "monitor_user"
      lighthouse_ch_password: "secure_password"
```
Лицензия
MIT

Автор
`" Дмитрий Климов “`
# LightHouse Role

Роль Ansible для установки и настройки LightHouse на Ubuntu 24.04.

Выполняет скачивание и распаковку статики LightHouse,
настройку сайта через шаблон Jinja2 и перезагрузку Nginx
при изменении конфигурации.

## Параметры

| Переменная | Значение | Назначение |
|---|---|---|
| lighthouse_url | Архив master VKCOM/lighthouse | Источник файлов |
| lighthouse_dir | /var/www/lighthouse | Директория сайта |
| lighthouse_port | 80 | Порт веб-интерфейса |

## Пример использования

```yaml
---
- name: Install LightHouse
  hosts: lighthouse
  become: true
  pre_tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
  roles:
    - lighthouse
```

## Зависимости

Для работы LightHouse требуется установленный Nginx.
Установка выполняется в основном playbook.

# Л06: Ansible - Roles & Nginx Vhosts

## Цель

Изучить структуру и применение Ansible ролей на практике. Настроить роль для установки Nginx и конфигурации виртуальных хостов (vhosts) с использованием шаблонов Jinja2.

## Структура проекта

* `playbook.yml` — главный сценарий (задает переменную `sites` и вызывает роль).
* `inventory.ini` — инвентарь (файл с хостами).
* `roles/nginx-vhosts/` — роль, содержащая:
  * `tasks/main.yml` — установка Nginx, создание директорий и копирование шаблонов.
  * `templates/site.conf.j2` — шаблон конфигурации виртуального хоста.
  * `templates/index.html.j2` — шаблон стартовой страницы.
  * `handlers/main.yml` — обработчик перезапуска Nginx.

## Ход выполнения

### 1. Запуск плейбука

Выполнена команда:
```bash
ansible-playbook -i inventory.ini playbook.yml -K
В ходе выполнения роль установила Nginx, создала папки /var/www/etis.com, /var/www/fizfak.com, /var/www/mehmat.ru, сгенерировала конфиги в /etc/nginx/conf.d/ и запустила обработчик restart nginx.


Результат выполнения:
<img width="974" height="347" alt="image" src="https://github.com/user-attachments/assets/67f08c95-9725-4568-8d65-9874f32e550a" />


text
PLAY RECAP *********************************************************************
localhost                  : ok=7    changed=4    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
2. Проверка виртуальных хостов
Проверка осуществляется через curl с указанием HTTP-заголовка Host, чтобы Nginx понял, к какому виртуальному хосту обращаются.

bash
curl localhost -H 'Host: fizfak.com'
curl localhost -H 'Host: mehmat.ru'
Сервер возвращает разные страницы в зависимости от заголовка.
<img width="974" height="615" alt="image" src="https://github.com/user-attachments/assets/ee7f93e3-144f-4c60-828e-635d603ccb59" />

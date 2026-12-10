
# Лабораторная работа №6: Ansible Roles & Nginx Vhosts

## Цель работы

Изучить структуру и применение Ansible ролей на практике. Настроить роль для установки Nginx и конфигурации виртуальных хостов (vhosts) с использованием шаблонов Jinja2.

## Структура проекта

```text
ansible_lab_L06/
├── inventory.ini
├── playbook.yml
└── roles/
    └── nginx-vhosts/
        ├── tasks/
        │   └── main.yml
        ├── templates/
        │   ├── site.conf.j2
        │   └── index.html.j2
        └── handlers/
            └── main.yml
```

* **`playbook.yml`** — главный сценарий (задает переменную `sites` и вызывает роль).
* **`inventory.ini`** — файл инвентаря (список хостов).
* **`roles/nginx-vhosts/`** — роль, содержащая логику развертывания:
  * **`tasks/main.yml`** — установка Nginx, создание директорий и копирование шаблонов.
  * **`templates/site.conf.j2`** — шаблон конфигурации виртуального хоста.
  * **`templates/index.html.j2`** — шаблон стартовой страницы.
  * **`handlers/main.yml`** — обработчик перезапуска Nginx.

---

## Ход выполнения

### 1. Запуск плейбука

Для запуска была выполнена команда:
```bash
ansible-playbook -i inventory.ini playbook.yml -K
```

В ходе выполнения роль успешно выполнила следующие действия:
* Установила пакет Nginx.
* Создала папки `/var/www/etis.com`, `/var/www/fizfak.com`, `/var/www/mehmat.ru`.
* Сгенерировала конфигурационные файлы в `/etc/nginx/conf.d/`.
* Сгенерировала файлы `index.html` для каждого сайта.
* Запустила обработчик `restart nginx`.

> **Результат выполнения (PLAY RECAP):**
> ```text
> localhost : ok=7 changed=4 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0
> ```
 <img width="974" height="347" alt="image" src="https://github.com/user-attachments/assets/7efc5ade-8586-4b57-a67f-eccb8790dbf9" />


### 2. Проверка виртуальных хостов

Проверка осуществляется через `curl` с указанием HTTP-заголовка `Host`, чтобы Nginx понял, к какому виртуальному хосту обращаются.

Выполненные команды:
```bash
curl localhost -H 'Host: fizfak.com'
curl localhost -H 'Host: mehmat.ru'
```

Сервер успешно возвращает разные страницы в зависимости от переданного заголовка.
<img width="687" height="598" alt="image" src="https://github.com/user-attachments/assets/76f16522-cc71-4264-95e2-cac3fedd4d75" />


---

## Итог

Создана роль `nginx-vhosts`, использующая циклы (`loop`) и шаблоны Jinja2 для динамической генерации конфигураций и страниц. Отработана проверка vhosts через HTTP-заголовки.
```

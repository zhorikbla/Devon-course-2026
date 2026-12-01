# Настройка сервера


## 10. Ansible

Управляющий узел: macOS, Apple Silicon.
Управляемый узел: Ubuntu Server 24.04 ARM64, devops-vm.

Проект расположен в каталоге ansible/.

Inventory:
- bootstrap.ini — первоначальный доступ от student.
- prod.ini — подключение пользователя devops по SSH-ключу.

Роли:
- base — базовые пакеты и Docker Engine;
- ssh — пользователи, SSH, sudo и UFW;
- nginx — обратный прокси;
- app — Docker-контейнер и проверка /health.

Образ: ghcr.io/zhorikbla/devops-ci-app
Версия образа задаётся полным SHA, а не latest.
Внутренний порт приложения: 5000.
Внешний доступ: Nginx, порт 80.
Проверка: /health.

Первоначальный запуск:
ansible-playbook -i inventory/bootstrap.ini site.yml --ask-become-pass

Повторный запуск:
ansible-playbook site.yml

Аудит:
ansible-playbook verify.yml

Проверена идемпотентность: changed=0.
Проверено восстановление после drift.
Проверено сохранение рабочего контейнера при ошибке загрузки образа.
- SHA проверенного образа: fd1f29cfa21fd0f87b00f16802175defebe8f8fe

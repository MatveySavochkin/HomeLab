# Home Lab

Корпоративная инфраструктура с нуля.

## Структура репозитория

- `docs/` — документация (IP-план, матрица доступа, changelog)
- `diagrams/` — схемы сети
- `opentofu/` — инфраструктура как код
- `ansible/` — конфигурация серверов
- `scripts/` — скрипты (PowerShell, Bash)
- `configs/` — конфигурационные файлы
- `postmortems/` — разбор инцидентов

## Основная информация

- **Внутренний домен:** corp.home.arpa
- **Гипервизор:** Proxmox VE
- **IP Proxmox:** 192.168.100.50
- **Файрвол:** OPNsense (FW01, LAN: 192.168.1.1)
- **VLAN:** 10 (SERVERS), 20 (LINUX), 30 (CLIENTS), 40 (MGMT)

## Документация

- [IP-план](docs/ip_plan.docx)
- [Матрица доступа](docs/Network_access_matrix.docx)
- [Схема наименований](docs/naming_scheme.docx)
- [Changelog](docs/CHANGELOG.md)


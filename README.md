# admin-linux
Описание навыков администрирования Linux
# Администрирование операционных систем Linux (Alt Linux, Kali Linux, Astra Linux)

> Компетенции в области администрирования Linux, полученные в рамках курса «Администрирование операционных систем» и практической работы с Kali Linux в РГУ нефти и газа им. И.М. Губкина.
**Репозиторий:** https://github.com/goloshumovmisha2005-design/admin-linux
---

## Компетенции

### Основы работы в Linux (Alt Linux Workstation)
- Установка ОС «Альт» (Alt Linux Workstation 10.4) с настройкой разделов, загрузчика, сетевых параметров.
- Работа с терминалом и оболочкой Bash: переменные, история команд, псевдонимы, функции.
- Работа с текстовой информацией: cat, grep, sed, awk, wc, регулярные выражения.
- Управление файлами и каталогами: создание, копирование, перемещение, удаление, ссылки, поиск find.
- Справочные системы: man, info, help, whatis, whereis.

### Управление пользователями и правами доступа
- Управление пользователями и группами: useradd, usermod, groupadd, chown, chgrp.
- Разграничение доступа: права доступа (chmod), специальные биты (sticky, SUID, SGID).
- Расширенные списки доступа (ACL: setfacl, getfacl).
- Делегирование привилегий через sudo.
- Настройка профилей пользователей (.bashrc, .bash_profile, .profile, /etc/skel).

### Мониторинг и диагностика системы
- Мониторинг процессов: ps, top, htop, pstree, lsof.
- Управление процессами: kill, killall, pkill, nice, renice, jobs, bg, fg.
- Мониторинг загрузки CPU, памяти, дискового ввода-вывода, сети: vmstat, iostat, sar, ss, netstat, iftop, iperf3.
- Анализ журналов и системных логов.
- Диагностика производительности: free, df, du, iotop, pidstat.

### Загрузка системы и управление службами
- Настройка загрузчика GRUB (изменение таймаута, удаление quiet, работа с initrd).
- Управление службами через systemd: systemctl, journalctl, systemd-analyze, cgroups.
- Создание собственных systemd-сервисов (юнит-файлы, ограничения ресурсов).

### Настройка сети и сетевые службы
- Настройка сетевых интерфейсов: Etcnet, NetworkManager, nmcli, nmtui.
- Управление разрешением имён: DNS (BIND9), зоны прямого и обратного просмотра.
- Настройка DHCP-сервера (статическая выдача, резервирование, резервный сервер).
- Настройка NFS (экспорт каталогов, монтирование, аутентификация).
- Удаленный доступ: SSH (ключи, отключение пароля), RDP, VNC, xrdp, TigerVNC, x11vnc.

### Безопасность и аутентификация
- Настройка Kerberos: KDC, принципалы, билеты, keytab-файлы.
- Развёртывание FreeIPA: централизованное управление пользователями и аутентификацией.
- Настройка Samba AD: контроллер домена Active Directory на Linux, ввод клиентов в домен.
- Настройка SSH-аутентификации по ключам, отключение входа по паролю.
- Межсетевой экран: iptables, nftables, firewall-cmd, ufw.

### Управление пакетами
- Работа с менеджерами пакетов: RPM, APT (apt-get, apt-cache).
- Установка, удаление, обновление пакетов.
- Управление репозиториями: sources.list, sources.list.d, art-repo.
- Работа с кэшем пакетов и очистка: apt-get clean, autoclean.
- Графические средства администрирования: ЦУС, Synaptic, alterator.
- Обновление ядра: update-kernel, remove-old-kernels.

### Управление конфигурациями
- Основы автоматизации с Ansible: inventory, playbooks, модули, переменные, факты, шаблоны Jinja2, роли.
- Основы автоматизации с Puppet: манифесты, ресурсы, классы, модули, сертификаты агентов.

### Управление дисками и файловыми системами
- Работа с блочными устройствами: fdisk, parted, lsblk.
- Создание и управление файловыми системами: mkfs, fsck, mount, umount.
- Менеджер логических томов LVM: PV, VG, LV, pvs, vgs, lvs.
- RAID-массивы: программный RAID, mdadm.

---

## Kali Linux 
## Инструменты для тестирования на проникновение
- **hping3** — генерация сетевых пакетов, SYN/UDP/ICMP-флуд для тестирования DDoS-защиты.
- **slowloris** — медленное истощение HTTP-соединений.
- **arpspoof** — ARP-спуфинг (атака «человек посередине»).
- **proxychains4** — анонимизация трафика через цепочки прокси.

### Инструменты для OSINT
- **theHarvester** — сбор email-адресов и поддоменов.
- **recon-ng** — фреймворк для сбора информации из открытых источников.
- **Maltego** — визуализация связей между объектами.
- **Shodan** — поиск устройств, подключенных к интернету.
- **Google Dorks** — расширенный поиск с использованием операторов Google.

### Инструменты для анализа трафика
- **tcpdump** — захват и анализ сетевых пакетов.
- **Wireshark** — графический анализ сетевого трафика.
- **nmap** — сканирование сети, обнаружение открытых портов и служб.

### Инструменты для криптовалютных расследований
- **Blockchair** — анализ блокчейна, поиск транзакций и адресов.
- **Arkham** — визуализация цепочек транзакций.
- **MetaSleuth** — анализ криптовалютных адресов и связей.
- **Mempool** — мониторинг неподтверждённых транзакций в сети Биткоин.

---

## 🛠️ Используемые технологии и инструменты

| Категория | Инструменты |
|----------|-------------|
| **ОС** | Alt Linux Workstation 10.4, Kali Linux, Ubuntu, Astra Linux |
| **Оболочка** | Bash |
| **Справочные системы** | man, info, help, whatis, whereis |
| **Управление процессами** | ps, top, htop, pstree, kill, killall, pkill, nice, renice, jobs, bg, fg, lsof |
| **Мониторинг** | vmstat, iostat, sar, ss, netstat, iftop, iperf3, iotop, pidstat, free, df, du |
| **Сетевые службы** | BIND9, DHCP, NFS, SSH, RDP, VNC, xrdp, TigerVNC, x11vnc |
| **Безопасность** | Kerberos, FreeIPA, Samba AD, sudo, ACL, SSH-ключи, iptables, nftables |
| **Управление конфигурациями** | Ansible, Puppet |
| **Управление пакетами** | RPM, APT, apt-get, apt-cache, art-repo, alterator, ЦУС, Synaptic |
| **Управление дисками** | fdisk, parted, lsblk, mkfs, fsck, mount, umount, LVM (pvs, vgs, lvs), mdadm |
| **Загрузка** | GRUB, systemd, systemctl, journalctl, systemd-analyze, cgroups |
| **Kali** | hping3, slowloris, arpspoof, proxychains4, theHarvester, recon-ng, Shodan, nmap, tcpdump, Wireshark |
| **Криптоаналитика** | Blockchair, Arkham, MetaSleuth, Mempool, Etherscan, Tronscan |

---

## Структура репозитория

```
linux-admin-labs/
├── README.md          # Этот файл
└── LICENSE            # MIT License
```

> *Примечание:* данный репозиторий содержит описание компетенций.

---

## Связанные репозитории

- [windows-server](https://github.com/goloshumovmisha2005-design/windows-server) — администрирование Windows Server
- [network](https://github.com/goloshumovmisha2005-design/network) — сетевые технологии
- [grid-security-pattern](https://github.com/goloshumovmisha2005-design/grid-security-pattern) — защита от DDoS (микросервисы)

---

## Лицензия

Проект распространяется под лицензией **MIT**.

## Автор

**Голошумов Михаил Дмитриевич**  
- GitHub: [goloshumovmisha2005-design](https://github.com/goloshumovmisha2005-design)
- Email: goloshumov.misha2005@gmail.com
```

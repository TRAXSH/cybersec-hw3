ДЗ 3. Работа с процессами и Nmap в Kali Linux

1. Сортировка процессов по CPU и работа с ошибками
Прогнал список процессов через ps aux --sort=-%cpu и закинул вывод в файл cpu_procs.txt, а ошибки отсек в /dev/null через 2> /dev/null. Отдельно проверил с кривой командой pss — файл остался пустым, ошибка внутрь не попала.

    ┌──(kali㉿kali)-[~]
    └─$ ps aux --sort=-%cpu > cpu_procs.txt 2> /dev/null
    head -n 10 cpu_procs.txt
    USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
    root         608  3.3  6.9 705488 141104 tty7    Ssl+ 10:20   0:02 /usr/lib/xorg/Xorg :0 -seat seat0 -auth /var/run/lightdm/root/:0 -nolisten tcp vt7 -novtswitch
    kali        1186  2.0  2.9 1011592 59036 ?       Sl   10:20   0:00 xfdesktop
    kali        1516  1.8  3.0 603960 62252 ?        Sl   10:20   0:00 /usr/bin/python3 /usr/bin/blueman-applet
    kali        2092  1.7  3.3 662716 67740 ?        Sl   10:20   0:00 /usr/bin/qterminal
    root           1  1.4  0.8  26528 16196 ?        Ss   10:20   0:01 /sbin/init splash
    kali        1123  1.3  6.9 1388580 140196 ?      Rl   10:20   0:00 xfwm4
    kali        1169  0.9  2.8 997320 56972 ?        Sl   10:20   0:00 xfce4-panel
    kali         961  0.7  2.0 765260 41996 ?        Ssl  10:20   0:00 xfce4-session
    kali        1191  0.7  2.1 980876 42972 ?        Sl   10:20   0:00 /usr/lib/x86_64-linux-gnu/xfce4/panel/wrapper-2.0 /usr/lib/x86_64-linux-gnu/xfce4/panel/plugins/libwhiskermenu.so 1 25165831 whiskermenu Whisker Menu Show a menu to easily access installed applications

    ┌──(kali㉿kali)-[~]
    └─$ pss aux --sort=-%cpu > cpu_procs_err.txt 2> /dev/null
    cat cpu_procs_err.txt

2. Топ-10 процессов текущего юзера в терминал и в файл
Через tee сделал так чтобы топ-10 процессов от юзера kali сразу печатались в консоль и параллельно писались в my_top10.txt.

    ┌──(kali㉿kali)-[~]
    └─$ ps -u $USER -o pid,user,%cpu,%mem,comm --sort=-%cpu | head -n 11 | tee my_top10.txt
        PID USER     %CPU %MEM COMMAND
       1123 kali      0.6  7.0 xfwm4
       1186 kali      0.6  2.9 xfdesktop
       2092 kali      0.5  3.4 qterminal
       1516 kali      0.5  3.0 blueman-applet
       1231 kali      0.3  2.4 wrapper-2.0
       1233 kali      0.3  1.5 wrapper-2.0
       1169 kali      0.3  2.8 xfce4-panel
        961 kali      0.2  2.1 xfce4-session
       1191 kali      0.2  2.1 wrapper-2.0
       1498 kali      0.2  2.2 applet.py

3. Сканирование scanme.nmap.org
Прочекал порты разными способами (списком, диапазоном и вперемешку), посмотрел версии сервисов (-sV) и ОС (-O), и отдельно прогнал только порты с выводом в grepable-формате прямо в терминал через -oG -.

    ┌──(kali㉿kali)-[~]
    └─$ nmap -p 22,80,443,9929,31337 scanme.nmap.org
    nmap -p 1-100 scanme.nmap.org
    nmap -p 22,80,9900-9950 scanme.nmap.org
    Starting Nmap 7.99 ( https://nmap.org ) at 2026-11-30 10:23 -0500
    Nmap scan report for scanme.nmap.org (45.33.32.156)
    Host is up (0.060s latency).
    Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f

    PORT      STATE    SERVICE
    22/tcp    open     ssh
    80/tcp    open     http
    443/tcp   filtered https
    9929/tcp  open     nping-echo
    31337/tcp filtered Elite

    ┌──(kali㉿kali)-[~]
    └─$ sudo nmap -sV -O -p 22,80,9929,31337 scanme.nmap.org
    Starting Nmap 7.99 ( https://nmap.org ) at 2026-11-30 10:24 -0500
    Nmap scan report for scanme.nmap.org (45.33.32.156)
    Host is up (0.091s latency).

    PORT      STATE    SERVICE    VERSION
    22/tcp    open     ssh        OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13 (Ubuntu Linux; protocol 2.0)
    80/tcp    open     http       Apache httpd 2.4.7 ((Ubuntu))
    9929/tcp  open     nping-echo Nping echo
    31337/tcp filtered Elite
    Aggressive OS guesses: AT&T BGW210 voice gateway (93%), Oracle Virtualbox Slirp NAT bridge (92%), QEMU user mode network gateway (90%)
    Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

    ┌──(kali㉿kali)-[~]
    └─$ nmap -p 22,80,443,9929,31337 -oG - scanme.nmap.org
    # Nmap 7.99 scan initiated Mon Nov 30 10:24:59 2026 as: /usr/lib/nmap/nmap --privileged -p 22,80,443,9929,31337 -oG - scanme.nmap.org
    Host: 45.33.32.156 (scanme.nmap.org)    Status: Up
    Host: 45.33.32.156 (scanme.nmap.org)    Ports: 22/open/tcp//ssh///, 80/open/tcp//http///, 443/filtered/tcp//https///, 9929/open/tcp//nping-echo///, 31337/filtered/tcp//Elite///
    # Nmap done at Mon Nov 30 10:25:05 2026 -- 1 IP address (1 host up) scanned in 5.67 seconds

4. Обертка для nmap на Python (nmap_wrapper.py)
Накидал скрипт который берет стандартные флаги и цели, гоняет nmap в XML и парсит результат в nmap_report.json. Поля service и os добавляются только если реально передавались флаги -sV, -O или -A, чтобы в отчете не было пустых и лишних ключей.

Без флагов детекта (в json только айпишник, хост и открытые порты):

    ┌──(kali㉿kali)-[~]
    └─$ python3 nmap_wrapper.py -p 22,80,9929 scanme.nmap.org && cat nmap_report.json
    [+] Готово! Отчет сохранен в nmap_report.json
    {
        "hosts": [
            {
                "ip": "45.33.32.156",
                "hostnames": [
                    "scanme.nmap.org",
                    "scanme.nmap.org"
                ],
                "open_ports": [
                    {
                        "port": 22,
                        "protocol": "tcp"
                    },
                    {
                        "port": 80,
                        "protocol": "tcp"
                    },
                    {
                        "port": 9929,
                        "protocol": "tcp"
                    }
                ]
            }
        ]
    }

С флагом -sV (добавился блок service, ключа os нет):

    ┌──(kali㉿kali)-[~]
    └─$ python3 nmap_wrapper.py -sV -p 22,80 scanme.nmap.org && cat nmap_report.json
    [+] Готово! Отчет сохранен в nmap_report.json
    {
        "hosts": [
            {
                "ip": "45.33.32.156",
                "hostnames": [
                    "scanme.nmap.org",
                    "scanme.nmap.org"
                ],
                "open_ports": [
                    {
                        "port": 22,
                        "protocol": "tcp",
                        "service": {
                            "name": "ssh",
                            "product": "OpenSSH",
                            "version": "6.6.1p1 Ubuntu 2ubuntu2.13",
                            "extrainfo": "Ubuntu Linux; protocol 2.0"
                        }
                    },
                    {
                        "port": 80,
                        "protocol": "tcp",
                        "service": {
                            "name": "http",
                            "product": "Apache httpd",
                            "version": "2.4.7",
                            "extrainfo": "(Ubuntu)"
                        }
                    }
                ]
            }
        ]
    }

Полный прогон с -sV -O и целями из файла targets.txt:

    ┌──(kali㉿kali)-[~]
    └─$ echo "scanme.nmap.org" > targets.txt
    sudo python3 nmap_wrapper.py -sV -O -p 22,80 -iL targets.txt && cat nmap_report.json
    [+] Готово! Отчет сохранен в nmap_report.json
    {
        "hosts": [
            {
                "ip": "45.33.32.156",
                "hostnames": [
                    "scanme.nmap.org",
                    "scanme.nmap.org"
                ],
                "open_ports": [
                    {
                        "port": 22,
                        "protocol": "tcp",
                        "service": {
                            "name": "ssh",
                            "product": "OpenSSH",
                            "version": "6.6.1p1 Ubuntu 2ubuntu2.13",
                            "extrainfo": "Ubuntu Linux; protocol 2.0"
                        }
                    },
                    {
                        "port": 80,
                        "protocol": "tcp",
                        "service": {
                            "name": "http",
                            "product": "Apache httpd",
                            "version": "2.4.7",
                            "extrainfo": "(Ubuntu)"
                        }
                    }
                ],
                "os": [
                    {
                        "name": "AT&T BGW210 voice gateway",
                        "accuracy": 93
                    },
                    {
                        "name": "Oracle Virtualbox Slirp NAT bridge",
                        "accuracy": 92
                    },
                    {
                        "name": "QEMU user mode network gateway",
                        "accuracy": 90
                    }
                ]
            }
        ]
    }

# Шпаргалка SOC

## Wireshark (фильтры)
Откуда у меня IP?             dhcp
Какой IP у сайта?             dns
Кто начал соединение?         tcp.flags.syn == 1
На какой сайт пошли?          tls.handshake.type == 1
Что внутри открытого HTTP?    http
Всё про один адрес            ip.addr == 1.2.3.4

## Windows (cmd)
Какие соединения открыты?     netstat -ano
Чья это программа?            tasklist /fi "PID eq 1234"
Узнать IP сайта               nslookup example.com
Очистить память DNS           ipconfig /flushdns
Скачать страницу              curl http://example.com
Какой у меня публичный IP?    curl https://api.ipify.org
Филтьр Wireshark показать SYN    tcp.flags.syn==1 && tcp.flags.ack==0

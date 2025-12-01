# VLESS sing-box tunnel on MikroTik (RouterOS 7)

Эта инструкция описывает быстрый и рабочий способ поднять **VLESS sing-box** в контейнере RouterOS, создать отдельный маршрут, и направлять трафик выбранных доменов через туннель.

Контейнер используется:  
https://hub.docker.com/r/wiktorbgu/vless-sing-box-tunnel-mikrotik

---

```rsc
/system/device-mode/print
```
Должно быть  container: yes

---

## 1. Создаём veth для контейнера

```rsc
/interface/veth/add name=vless-veth address=192.168.254.2/30 gateway=192.168.254.1
/ip/address/add address=192.168.254.1/30 interface=vless-veth
```

---

## 2. Создаём envlist с параметрами VLESS

```rsc
/container envs
add list=vless-envs key=REMOTE_ADDRESS value=<IP_ВПСКИ> 
add list=vless-envs key=REMOTE_PORT value=443
add list=vless-envs key=ID value=<UUID>
add list=vless-envs key=FLOW value=xtls-rprx-vision
add list=vless-envs key=FINGER_PRINT value=chrome
add list=vless-envs key=SERVER_NAME value=google.com
add list=vless-envs key=PUBLIC_KEY value=<public_key>
add list=vless-envs key=SHORT_ID value=<короткий_id>
```

---

## 3. Включаем контейнеры

```rsc
/container/config/set registry-url=https://registry-1.docker.io
/file/make-dir docker/vless
```

---

## 4. Добавляем контейнер

```rsc
/container/add     remote-image=wiktorbgu/vless-sing-box-tunnel-mikrotik     interface=vless-veth     root-dir=docker/vless     envlist=vless-envs     dns=1.1.1.1,8.8.8.8
```

Старт:

```rsc
/container/start 0
```

Проверка:

```rsc
/container/print
/log/print where topics~"container"
```

---

## 5. NAT для контейнера

```rsc
/ip/firewall/nat/add     chain=srcnat     action=masquerade     out-interface-list=WAN     src-address=192.168.254.0/30     comment="masq vless container"
```

---

## 6. Создаём таблицу маршрутизации

```rsc
/routing/table/add name=vless fib
/ip/route/add dst-address=0.0.0.0/0 gateway=192.168.254.2 routing-table=vless
```

---

## 7. Адрес‑листы

### Домены для туннеля:

```rsc
/ip/firewall/address-list
add list=vless-domains address=youtube.com comment="VLESS"
add list=vless-domains address=googlevideo.com comment="VLESS"
add list=vless-domains address=ytimg.com comment="VLESS"
add list=vless-domains address=ggpht.com comment="VLESS"
add list=vless-domains address=instagram.com comment="VLESS"
add list=vless-domains address=cdninstagram.com comment="VLESS"
```

### IP‑адреса под PBR:

```rsc
/ip/firewall/address-list/add list=vless-ips address=0.0.0.0 comment="init"
```

---

## 8. Скрипт автообновления DNS → IP

```rsc
/system/script/add name=vless-sync policy=read,write,test source="
    :local countAdded 0;
    :local domList [/ip/firewall/address-list/find where list="vless-domains"];

    :foreach d in=$domList do={
        :local dom [/ip/firewall/address-list get $d address];
        :if ([:typeof [:toip $dom]] = "ip") do={
        } else={
            :foreach i in=[/ip/dns/cache/find where (name~$dom && type=A)] do={
                :local ip [/ip/dns/cache get $i data];
                :if ([:len [/ip/firewall/address-list find where (list="vless-ips" && address=$ip)]] = 0) do={
                    /ip/firewall/address-list add list="vless-ips" address=$ip comment=("auto:" . $dom);
                    :set countAdded ($countAdded + 1);
                }
            }
        }
    };

    :if ($countAdded > 0) do={
        :log info ("[vless-sync] added IPs: " . $countAdded);
    }
"
```

### Планировщик

```rsc
/system/scheduler/add name=vless-sync interval=1m on-event=vless-sync
```

---

## 9. Mangle - policy‑based routing

```rsc
/ip/firewall/mangle/add     chain=prerouting     src-address=192.168.0.0/24     dst-address-list=vless-ips     action=mark-routing     new-routing-mark=vless     passthrough=yes     comment="To VLESS for selected sites"
```

---

## 10. Отключить FastTrack

Без этого PBR не работает.

```rsc
/ip/firewall/filter/disable [find where action=fasttrack-connection]
```

---

## 11. Проверка

### Трафик в контейнер:

```rsc
/tool/torch interface=vless-veth
```

### Статистика mangle:

```rsc
/ip/firewall/mangle/print stats where new-routing-mark=vless
```

### NAT контейнера:

```rsc
/ip/firewall/nat/print stats where comment="masq vless container"
```

---

## Готово  
RouterOS теперь направляет трафик выбранных доменов в VLESS-туннель через sing-box контейнер.  
Если нужен вариант под Proxmox VM вместо контейнера — структура остаётся той же, меняется только шлюз.

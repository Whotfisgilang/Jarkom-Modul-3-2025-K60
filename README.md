# Jarkom-Modul-3-2025-K60    

## Anggota Kelompok

| Nama                    | NRP        |
| ----------------------- | ---------- |
| Gemilang Ananda Lingua  | 5027241072 |
| Afriza Tristan Calendra Rajasa    | 5027241106 |

---

# Prefix IP

| Kelompok | Prefix IP |
| -------- | --------- |
| K-60     | 192.241   |

---

## Soal 1 — Topologi dan IP Forwarding
<img width="1316" height="837" alt="image" src="https://github.com/user-attachments/assets/8d909e5a-4933-43d2-8864-b90b20bb44ff" />

### Deskripsi
Membuat topologi jaringan Middle Earth berdasarkan subnet kelompok K-60.

### Langkah-langkah
Kosongkan `resolv.conf` dan aktifkan IP forwarding di Durin (router):
```bash
rm /etc/resolv.conf
touch /etc/resolv.conf
sysctl -w net.ipv4.ip_forward=1
```

Coba ping antar host untuk memastikan konektivitas.

---

## Soal 2 — DHCP Server dan Relay

### Aldarion (DHCP Server)
Instal DHCP server:
```bash
apt update -y
apt install -y isc-dhcp-server
```

Konfigurasi `/etc/dhcp/dhcpd.conf`:
```bash
default-lease-time 600;
max-lease-time 7200;
authoritative;

# Subnet 1 (Human Clients)
subnet 192.241.1.0 netmask 255.255.255.0 {
  range 192.241.1.6 192.241.1.34;
  range 192.241.1.68 192.241.1.94;
  option routers 192.241.1.1;
  option broadcast-address 192.241.1.255;
  option domain-name-servers 192.241.3.2;
}

# Subnet 2 (Elf Clients)
subnet 192.241.2.0 netmask 255.255.255.0 {
  range 192.241.2.35 192.241.2.67;
  range 192.241.2.96 192.241.2.121;
  option routers 192.241.2.1;
  option broadcast-address 192.241.2.255;
  option domain-name-servers 192.241.3.2;
}

# Subnet 3 (Database Realm / Fixed)
subnet 192.241.3.0 netmask 255.255.255.0 {
  host khamul {
    hardware ethernet 02:42:04:df:0f:00;
    fixed-address 192.241.3.95;
  }
  option routers 192.241.3.1;
  option broadcast-address 192.241.3.255;
  option domain-name-servers 192.241.3.2;
}

# Subnet 4 (Link ke Minastir)
subnet 192.241.4.0 netmask 255.255.255.0 {
  option routers 192.241.4.1;
  option broadcast-address 192.241.4.255;
  option domain-name-servers 192.241.4.2;
}
```

---

### Durin (DHCP Relay)
Instal DHCP relay:
```bash
apt install -y isc-dhcp-relay
```

Konfigurasi `/etc/default/isc-dhcp-relay`:
```bash
SERVERS="192.241.4.2"
INTERFACES="eth1 eth2 eth3 eth4"
OPTIONS=""
```

Restart service:
```bash
service isc-dhcp-relay restart
```

Verifikasi dengan `dhclient` di host lain:
(kasih foto disini choon)

---

## Soal 3 — DNS Forwarder (Minastir)

Instal Bind9:
```bash
apt install -y bind9
```

Konfigurasi `/etc/bind/named.conf.options`:
```bash
options {
    directory "/var/cache/bind";

    forwarders {
        192.168.122.1;
    };

    allow-query { any; };
    listen-on { any; };
    recursion yes;
};
```

Atur `resolv.conf`:
```bash
echo "nameserver 127.0.0.1" > /etc/resolv.conf
service named restart
```

### Uji Coba
- Jalankan `dig` di Minastir, hasil harus menunjuk ke `127.0.0.1`
- Jalankan `dig` di host lain, hasil harus menunjuk ke IP Minastir.

(kasih foto disini choon)
(kasih foto disini choon)

---

## Soal 4 — DNS Master & Slave

### Erendis (DNS Master)
`/etc/bind/named.conf.options`:
```bash
options {
    directory "/var/cache/bind";
    listen-on port 53 { any; };
    listen-on-v6 { none; };
    allow-query { 192.241.0.0/16; };
    recursion yes;
    auth-nxdomain no;
    forwarders { 192.168.122.1; };
};
```

`/etc/bind/named.conf.local`:
```bash
zone "k60.com" {
    type master;
    file "/etc/bind/zones/k60.com";
    allow-transfer { 192.241.3.3; };
};
```

`/etc/bind/zones/k60.com`:
```bash
$TTL    604800
@   IN  SOA ns1.k60.com. admin.k60.com. (
        2025102801 ; Serial
        604800     ; Refresh
        86400      ; Retry
        2419200    ; Expire
        604800 ) ; Negative Cache TTL

@   IN  NS  ns1.k60.com.
@   IN  NS  ns2.k60.com.

ns1             IN  A   192.241.3.2
ns2             IN  A   192.241.3.3

palantir    IN  A   192.241.4.3
elros       IN  A   192.241.1.6
pharazon    IN  A   192.241.2.2
elendil     IN  A   192.241.1.2
isildur     IN  A   192.241.1.3
anarion     IN  A   192.241.1.4
galadriel   IN  A   192.241.2.6
celeborn    IN  A   192.241.2.5
oropher     IN  A   192.241.2.4
```

---

### Amdir (DNS Slave)
`/etc/bind/named.conf.options`:
```bash
options {
    directory "/var/cache/bind";
    listen-on port 53 { any; };
    listen-on-v6 { none; };
    allow-query { 192.241.0.0/16; };
    recursion yes;
};
```

`/etc/bind/named.conf.local`:
```bash
zone "k60.com" {
    type slave;
    masters { 192.241.3.2; };
    file "/etc/bind/zones/k60.com";
};
```

Restart bind9 di kedua server:
```bash
service named restart
```

Uji dengan `dig`:
(kasih foto disini choon)
(kasih foto disini choon)

---

## Soal 5 — CNAME dan TXT Record

Tambahkan pada `/etc/bind/zones/k60.com` di Erendis:
```bash
; Alias
www         IN  CNAME k60.com.

; TXT records (pesan rahasia)
elros       IN  TXT "Cincin Sauron"
pharazoan   IN  TXT "Aliansi Terakhir"
```

Restart bind9:
```bash
service named restart
```

### Uji Coba
Gunakan:
```bash
dig elros.k60.com TXT
dig pharazoan.k60.com TXT
```

(kasih foto disini choon)
(kasih foto disini choon)

# Jarkom-Modul-3-2025-K60

## Anggota Kelompok

| No | Nama                   | NRP         |
|----|------------------------|-------------|
| 1  | Gemilang Ananda Lingua | 5027241072  |
| 2  | Afriza Tristan Calendra Rajasa | 5027241106  |

# Setup dan Instalasi

---

## Soal 1 — Topologi dan Pembagian Subnet

### Deskripsi
Pada soal ini, diminta untuk membuat topologi jaringan sesuai dengan struktur kerajaan Middle Earth.  
Durin berperan sebagai **router utama** dan penghubung ke jaringan luar (WAN).  
Terdapat beberapa subnet besar:
- **Kingdom of Dwarves** (Durin, Aldarion)
- **Kingdom of Elves** (Gilgalad, Amandil)
- **Kingdom of Humans** (Arveleg, Aranarth)
- **Domain of Valar** (Elros, Pharazon, Minastir)
- **Database Realm** (Palantir, Narvi)
- **DNS Realm** (Erendis, Amdir)

### Topologi
*(tambahkan gambar topologi di sini)*

---

### Configuration

- **Durin (Router + DHCP Relay)**
```bash
auto eth0
iface eth0 inet dhcp

auto eth1
iface eth1 inet static
    address 192.241.1.1
    netmask 255.255.255.0

auto eth2
iface eth2 inet static
    address 192.241.2.1
    netmask 255.255.255.0

auto eth3
iface eth3 inet static
    address 192.241.3.1
    netmask 255.255.255.0

auto eth4
iface eth4 inet static
    address 192.241.4.1
    netmask 255.255.255.0
```

Aktifkan IP forwarding:
```bash
echo 1 > /proc/sys/net/ipv4/ip_forward
sed -i 's/#net.ipv4.ip_forward=1/net.ipv4.ip_forward=1/' /etc/sysctl.conf
sysctl -p
```

Tambahkan name server:
```bash
echo "nameserver 192.168.122.1" > /etc/resolv.conf
```

---

- **Aldarion (DHCP Server)**
```bash
auto eth0
iface eth0 inet static
    address 192.241.1.2
    netmask 255.255.255.0
    gateway 192.241.1.1
```

Tambahkan resolver DNS:
```bash
echo "nameserver 192.168.122.1" > /etc/resolv.conf
apt update
```

Install DHCP server:
```bash
apt install -y isc-dhcp-server
```

Konfigurasi DHCP:
```bash
cat <<EOF > /etc/dhcp/dhcpd.conf
subnet 192.241.1.0 netmask 255.255.255.0 {
    range 192.241.1.50 192.241.1.100;
    option routers 192.241.1.1;
    option broadcast-address 192.241.1.255;
    option domain-name-servers 192.168.122.1;
}

subnet 192.241.2.0 netmask 255.255.255.0 {
    range 192.241.2.50 192.241.2.100;
    option routers 192.241.2.1;
    option broadcast-address 192.241.2.255;
    option domain-name-servers 192.168.122.1;
}

subnet 192.241.3.0 netmask 255.255.255.0 {
    range 192.241.3.50 192.241.3.100;
    option routers 192.241.3.1;
    option broadcast-address 192.241.3.255;
    option domain-name-servers 192.168.122.1;
}

subnet 192.241.4.0 netmask 255.255.255.0 {
    range 192.241.4.50 192.241.4.100;
    option routers 192.241.4.1;
    option broadcast-address 192.241.4.255;
    option domain-name-servers 192.168.122.1;
}
EOF
```

Set interface DHCP:
```bash
echo 'INTERFACESv4="eth0"' > /etc/default/isc-dhcp-server
service isc-dhcp-server restart
```

---

- **Kingdom of Elves (Gilgalad, Amandil)**  
Konfigurasi untuk klien DHCP di Kingdom of Elves:
```bash
auto eth0
iface eth0 inet dhcp
```

- **Kingdom of Humans (Arveleg, Aranarth)**  
Konfigurasi untuk klien DHCP di Kingdom of Humans:
```bash
auto eth0
iface eth0 inet dhcp
```

- **Domain of Valar (Elros, Pharazon, Minastir)**  
Konfigurasi untuk klien DHCP di Domain of Valar:
```bash
auto eth0
iface eth0 inet dhcp
```

- **Database Realm (Palantir, Narvi)**  
Konfigurasi untuk klien DHCP di Database Realm:
```bash
auto eth0
iface eth0 inet dhcp
```

- **DNS Realm (Erendis, Amdir)**  
Konfigurasi untuk klien DHCP di DNS Realm:
```bash
auto eth0
iface eth0 inet dhcp
```

---

## Soal 2 — DHCP Relay

### Deskripsi
Pada soal ini, Durin berfungsi sebagai DHCP Relay agar subnet lain tetap dapat menerima IP dari Aldarion walau tidak terhubung langsung.

Install DHCP relay:
```bash
apt install -y isc-dhcp-relay
```

Konfigurasi relay:
```bash
cat <<EOF > /etc/default/isc-dhcp-relay
SERVERS="192.241.1.2"
INTERFACES="eth1 eth2 eth3 eth4"
OPTIONS=""
EOF
```

Restart service:
```bash
service isc-dhcp-relay restart
```

---

## Soal 3 — Klien DHCP

### Deskripsi
Setiap klien di jaringan (Gilgalad, Elros, dll.) harus mendapatkan IP otomatis dari DHCP server.

- **Gilgalad**
```bash
auto eth0
iface eth0 inet dhcp
```
- **Elros**
```bash
auto eth0
iface eth0 inet dhcp
```
Setelah itu jalankan:
```bash
dhclient
ip a
ping -c 3 8.8.8.8
```

---

## Soal 4 — NAT dan Internet Access

Tambahkan NAT agar seluruh jaringan internal dapat mengakses internet:
```bash
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE -s 192.241.0.0/16
```

Uji koneksi di semua node:
```bash
ping -c 3 8.8.8.8
ping google.com
```

---

## Soal 5 — Validasi DHCP Lease

Cek lease di Aldarion:
```bash
cat /var/lib/dhcp/dhcpd.leases
```

---

## Kesimpulan

- Durin berfungsi sebagai router utama dan DHCP relay.
- Aldarion berfungsi sebagai DHCP server.
- Semua klien berhasil mendapatkan IP secara dinamis.
- Semua host dapat terhubung ke internet melalui NAT.

---

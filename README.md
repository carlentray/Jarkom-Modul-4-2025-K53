# Jarkom-Modul-4-2025-K53

| **Nama** | **NRP** |
| :--- | :--- |
| **Raynard Carlent** | 5027241109 |
| **M Alfaeran A. R.** | 5027241115 |

## Link Spreadsheets
https://docs.google.com/spreadsheets/d/1tqxo3-bMLF5MNy3ov5wj1w4hfzHPmXCvvOMf-CzzrCA/edit?usp=sharing

<img width="1488" height="870" alt="image" src="https://github.com/user-attachments/assets/cf037259-5e17-439a-9d80-0afe0882e512" />

## Tabel 1: Pembagian Rute & Kebutuhan Host

Berikut adalah pemetaan setiap subnet berdasarkan lokasi Switch dan perangkat yang terhubung.

| ID | Lokasi (Switch) | Host / Node Terhubung | Total Host | Netmask |
| :--- | :--- | :--- | :---: | :---: |
| **A1** | LAN Switch 2 | Mirdain, Arthedain | 874 | /22 |
| **A2** | LAN Switch 11 | Beacon, Silmarils | 660 | /22 |
| **A3** | LAN Switch 5 | Khazad, Melkor | 502 | /23 |
| **A4** | LAN Switch 4 | Balrog, Thranduil, Gothmog | 469 | /23 |
| **A5** | LAN Switch 8 | Lindon, Shadow, Anarion | 298 | /23 |
| **A6** | LAN Switch 1 | Morgul, Mirkwood | 125 | /25 |
| **A7** | LAN Switch 6 | Edhil, Palantir | 119 | /25 |
| **A8** | LAN Switch 13 | Elrond, Erendis | 63 | /25 |
| **A9** | LAN Switch 9 | Imrahil, Utumno | 33 | /26 |
| **A10** | LAN Switch 10 | Doriath, Arnor | 27 | /27 |
| **A11** | LAN Switch 7 | Fornost | 21 | /27 |
| **A12** | LAN Switch 3 | IronCrown, Grond, Hobbiton | 13 | /28 |
| **A13** | WAN Switch 12 | Router Minastir, Amroth, Throne, Morgoth | 4 | /29 |
| **A14** | LAN Erebor | 2 Host (Node Erebor) | 2 | /30 |
| **A15** | WAN P2P | Amonsul <> NAT1 | 2 | /30 |
| **A16** | WAN P2P | Amonsul <> Valinor | 2 | /30 |
| **A17** | WAN P2P | Amonsul <> Eregion | 2 | /30 |
| **A18** | WAN P2P | Amonsul <> Minastir | 2 | /30 |
| **A19** | WAN P2P | Valinor <> Valmar | 2 | /30 |
| **A20** | WAN P2P | Valmar <> Gwaith | 2 | /30 |
| **A21** | WAN P2P | Eregion <> Numenor | 2 | /30 |
| **A22** | WAN P2P | Numenor <> Gudar | 2 | /30 |
| **A23** | WAN P2P | Numenor <> Mordor | 2 | /30 |
| **A24** | WAN P2P | Minastir <> Aner | 2 | /30 |
| **A25** | WAN P2P | Mordor <> Erein | 2 | /30 |
| **A26** | WAN P2P | Throne <> Erebor | 2 | /30 |

Perancangan pada tabel tersebut didasarkan pada strategi pengelompokan logis di mana setiap Switch fisik diperlakukan sebagai satu titik agregasi atau Broadcast Domain tunggal. Dalam desain ini, seluruh end-device yang terhubung ke perangkat switch yang sama digabungkan menjadi satu subnet, alih-alih memecahnya menjadi subnet-subnet kecil per port. Pendekatan ini dipilih untuk menyederhanakan tabel routing pada router dan meningkatkan efisiensi manajemen jaringan. Selain itu, urutan subnet disusun secara descending (dari kebutuhan host terbesar hingga terkecil) sebagai prasyarat utama metode VLSM untuk mencegah terjadinya tumpang tindih (overlapping) alamat IP saat alokasi dilakukan.

<br>

## Tabel 2: Alokasi IP Address (VLSM)

Detail teknis pengalamatan IP dengan *Base Network* `10.90.0.0`.

| ID | Network ID | Netmask | Range IP Valid | Broadcast ID |
| :--- | :--- | :--- | :--- | :--- |
| **A1** | `10.90.0.0` | `255.255.252.0` | `10.90.0.1` - `10.90.3.254` | `10.90.3.255` |
| **A2** | `10.90.4.0` | `255.255.254.0` | `10.90.4.1` - `10.90.7.254` | `10.90.7.255` |
| **A3** | `10.90.8.0` | `255.255.254.0` | `10.90.8.1` - `10.90.9.254` | `10.90.9.255` |
| **A4** | `10.90.10.0` | `255.255.254.0` | `10.90.10.1` - `10.90.11.254` | `10.90.11.255` |
| **A5** | `10.90.12.0` | `255.255.254.0` | `10.90.12.1` - `10.90.13.254` | `10.90.13.255` |
| **A6** | `10.90.14.0` | `255.255.255.128` | `10.90.14.1` - `10.90.14.126` | `10.90.14.127` |
| **A7** | `10.90.14.128` | `255.255.255.128` | `10.90.14.129` - `10.90.14.254` | `10.90.14.255` |
| **A8** | `10.90.15.0` | `255.255.255.128` | `10.90.15.1` - `10.90.15.126` | `10.90.15.127` |
| **A9** | `10.90.15.128` | `255.255.255.192` | `10.90.15.129` - `10.90.15.190` | `10.90.15.191` |
| **A10** | `10.90.15.192` | `255.255.255.224` | `10.90.15.193` - `10.90.15.222` | `10.90.15.223` |
| **A11** | `10.90.15.224` | `255.255.255.224` | `10.90.15.225` - `10.90.15.254` | `10.90.15.255` |
| **A12** | `10.90.16.0` | `255.255.255.240` | `10.90.16.1` - `10.90.16.14` | `10.90.16.15` |
| **A13** | `10.90.16.16` | `255.255.255.248` | `10.90.16.17` - `10.90.16.22` | `10.90.16.23` |
| **A14** | `10.90.16.24` | `255.255.255.252` | `10.90.16.25` - `10.90.16.26` | `10.90.16.27` |
| **A15** | `10.90.16.28` | `255.255.255.252` | `10.90.16.29` - `10.90.16.30` | `10.90.16.31` |
| **A16** | `10.90.16.32` | `255.255.255.252` | `10.90.16.33` - `10.90.16.34` | `10.90.16.35` |
| **A17** | `10.90.16.36` | `255.255.255.252` | `10.90.16.37` - `10.90.16.38` | `10.90.16.39` |
| **A18** | `10.90.16.40` | `255.255.255.252` | `10.90.16.41` - `10.90.16.42` | `10.90.16.43` |
| **A19** | `10.90.16.44` | `255.255.255.252` | `10.90.16.45` - `10.90.16.46` | `10.90.16.47` |
| **A20** | `10.90.16.48` | `255.255.255.252` | `10.90.16.49` - `10.90.16.50` | `10.90.16.51` |
| **A21** | `10.90.16.52` | `255.255.255.252` | `10.90.16.53` - `10.90.16.54` | `10.90.16.55` |
| **A22** | `10.90.16.56` | `255.255.255.252` | `10.90.16.57` - `10.90.16.58` | `10.90.16.59` |
| **A23** | `10.90.16.60` | `255.255.255.252` | `10.90.16.61` - `10.90.16.62` | `10.90.16.63` |
| **A24** | `10.90.16.64` | `255.255.255.252` | `10.90.16.65` - `10.90.16.66` | `10.90.16.67` |
| **A25** | `10.90.16.68` | `255.255.255.252` | `10.90.16.69` - `10.90.16.70` | `10.90.16.71` |
| **A26** | `10.90.16.72` | `255.255.255.252` | `10.90.16.73` - `10.90.16.74` | `10.90.16.75` |

Implementasi teknis pengalamatan pada tabel tersebut menggunakan blok dasar 10.90.0.0 dengan metode Variable Length Subnet Masking (VLSM). Alokasi dilakukan secara berurutan (contiguous) dari subnet terbesar ke terkecil untuk memastikan tidak ada celah alamat yang terbuang (wasted IP). Sebagai contoh efisiensi, subnet dengan kepadatan host tinggi seperti A1 dan A2 menggunakan prefix /22 (menyediakan 1022 IP), sementara koneksi Point-to-Point antar router (WAN) dibatasi secara ketat menggunakan prefix /30 (hanya 2 IP). Hal ini memastikan bahwa ruang alamat IP dimanfaatkan seoptimal mungkin sesuai dengan beban spesifik di setiap segmen jaringan.

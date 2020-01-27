## Hydra
Hydra adalah tool untuk melakukan hacking password dengan menggunakan brute force, yaitu menggunakan banyak kamus yang berisikan untuk melakukan kemungkinan pada password atau username yang digunakan

## Step by step
`Testing IP IP Addres yang jadi target Scaning port`
<br/>
Pada langkah ini kita akan chek port yang terbuka dari server. kita akan mendapatkan port yang terbuka dari server, seperti pada gambar terlihat port ssh dengan state open , Port 22 ini yang nantinya kita akan gunakan dalam hack dengan menggunakan tool hydra. Cara scaning port dengan linux yaitu: nmap ip address tujuan
`nmap 45.77.246.82`
## BruteForce
`Hydra –L (sources kamus username) –P (sources kamus password) IP tujuan SSH Contoh : Hydra -L Username.txt -P Password.txt 45.77.246.82 SSH Sesudah mendapatkan Username dan Password Server lalu kita cek disuricatanya apakah Lognya ada atau tidak`
## Untuk melihat Lognya dengan menggunakan perintah:
`cat /var/log/suricata/fast.log`
## Hasilnya :
`01/26/2020-02:17:11.007193 [] [1:2019876:4] ET SCAN SSH BruteForce Tool with fake PUTTY version [] [Classification: Detection of a Network Scan] [Priority: 3] {TCP} 49.88.112.113:27808 -> 45.77.246.82:22`
<br />
`01/26/2020-03:47:45.693817 [] [1:2019876:4] ET SCAN SSH BruteForce Tool with fake PUTTY version [] [Classification: Detection of a Network Scan] [Priority: 3] {TCP} 49.88.112.113:50846 -> 45.77.246.82:22`

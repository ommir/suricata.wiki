## Install Libary berikut dengan syntax dibawah
`sudo apt-get install libpcre3-dbg libpcre3-dev autoconf automake libtool libpcap-dev libnet1-dev libyaml-dev zlib1g-dev libcap-ng-dev libmagic-dev libjansson-dev libjansson4`
## Download Suricata
`wget https://www.openinfosecfoundation.org/download/suricata-3.1.2.tar.gz`
## Extraxt Hasil Download Suricata tadi
`tar -xvf suricata-3.1.2.tar.gz`
## Lalu masuk ke folder hasil extraxt tadi
`cd suricata-3.1.2 ls`
## Running syntak berikut agar suricata bisa melakukan IPS
`./configure --enable-nfqueue --prefix=/usr --sysconfdir=/etc --localstatedir=/var`
## Compile dan Intsall Suricata
`sudo make sudo make install`
## Konfigurasi IDS Suricata
`make install-rules`
ip route:
default via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100
8.8.8.8 via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15 metric 100
10.0.2.2 dev enp0s3 proto dhcp scope link src 10.0.2.15 metric 100
10.240.112.5 via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100
192.168.1.1 via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100

------------

1.1.1.1 
przewidywania:
Przez bramę domyślną.

ip route get 1.1.1.1:
1.1.1.1 via 10.0.2.2 dev enp0s3 src 10.0.2.15 uid 1000

Zgodnie z przewidywaniami, żadna reguła nie spełnia kryteriów, po za default.

------------

10.0.2.2 (adres sąsiada z podsieci - w tym przypadku bramy)
przewidywania:
Przez bramę domyślną.

ip route get 10.0.2.2
10.0.2.2 dev enp0s3 src 10.0.2.15 uid 1000

bezpośrednio - bo taka instrukcja była w bramie routingu: `10.0.2.2 dev enp0s3 proto dhcp scope link src 10.0.2.15 metric 100`.
Pasują jeszcze dwie reguły (default oraz 10.0.2.0/24), ale ta najdokładniej opisuje - przysłania pozostałe.

------------

127.0.0.1
przewidywania:
loopback

ip route get 127.0.0.1:
local 127.0.0.1 dev lo src 127.0.0.1 uid 1000

Zgodnie z przewidywaniami - lo - loopback.
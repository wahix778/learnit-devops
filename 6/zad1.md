# Raport diagnostyczny domeny example.com

## 1. Rozwiązywanie nazwy DNS
- Polecenie: `dig example.com A`
- Status: NOERROR
- Adresy IP: 172.66.147.243, 104.20.23.154
- Wniosek: domena poprawnie rozwiązuje się na adresy IPv4.

## 2. Hierarchia DNS
- Polecenie: `dig +trace example.com`
- Root: i.root-servers.net
- TLD: b.gtld-servers.net
- Serwer autorytatywny: elliott.ns.cloudflare.com
- Wniosek: delegacja DNS działa poprawnie. Wystąpiły timeouty zapytań IPv6, które nie uniemożliwiły otrzymania końcowej odpowiedzi.

## 3. Rekordy pocztowe
- Polecenie: `dig example.com MX`
- Wynik: MX 0 .
- Wniosek: domena posiada rekord Null MX, czyli nie przyjmuje poczty.

## 4. Dostępność portów
- Polecenia:
  - `nc -vz -w 5 example.com 80`
  - `nc -vz -w 5 example.com 443`
- Wynik: oba porty dostępne.
- Wniosek: połączenie TCP działa. Zaobserwowano jednak przejściowy błąd rozwiązywania nazwy DNS.

## 5. Odpowiedź HTTP
- Polecenia:
  - `curl -I http://example.com`
  - `curl -I https://example.com`
- Wynik: HTTP 200 w obu przypadkach.
- Wniosek: serwer poprawnie odpowiada na żądania HEAD.

## Wniosek końcowy

Nie stwierdzono trwałej awarii strony. Proponowane rozwiązanie to sprawdzenie połączenia z internetem, ustawień lokalnych rekordów DNS. Warto wykonać powyższe polecenia na komputerze, którego dotyczy problem i porównać wyniki.
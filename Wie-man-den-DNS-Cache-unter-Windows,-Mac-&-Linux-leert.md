Dieser Artikel behandelt Möglichkeiten zum Löschen Ihres DNS-Caches auf verschiedenen Betriebssystemen, falls sich Ihre Online-Informationen wie DNS nach der Verbindung mit dem VPN-Server nicht zu ändern scheinen.

## Windows

Öffnen Sie CMD mit Administratorrechten. Geben Sie dies in das neue Fenster ein:

    ipconfig /flushdns

## macOS

Bitte öffnen Sie zuerst das Terminal.

Geben Sie entsprechend Ihrer Betriebssystemversion diese Befehle ein und geben Sie das Passwort für root (Benutzerkonto) ein, um den DNS-Cache zu leeren.

### OS X 12 (Sierra) und später

    sudo killall -HUP mDNSResponder;sudo killall mDNSResponderHelper;sudo dscacheutil -flushcache

### OS X 11 (El Capitan) und OS X 12 (Sierra)

    sudo killall -HUP mDNSResponder

### OS X 10.10 (Yosemite) Versionen 10.10.4+

    sudo dscacheutil -flushcache;sudo killall -HUP mDNSResponder

### Versionen 10.10.1, 10.10.2, 10.10.3

    sudo discoveryutil udnsflushcaches

## Linux

Öffnen Sie Terminal und geben Sie diesen Befehl ein:

    sudo /etc/init.d/nscd neu starten


Bitte verbinden Sie sich jetzt wieder mit dem VPN-Server und überprüfen Sie, ob Ihre Online-Informationen auf [ipleak.net](https://ipleak.net/) korrekt angezeigt werden.


🪛 Schritt 1: wpa_supplicant.conf erstellen

Öffne auf der Boot-Partition der SD-Karte (das, was du auf deinem PC siehst) die Datei
wpa_supplicant.conf
und schreib das hier rein 👇

ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=DE

network={
    ssid="Schulnetz"                # <-- ändere das auf den echten WLAN-Namen
    key_mgmt=WPA-EAP
    eap=PEAP
    identity="dein.schulname@schule.de"  # <-- dein Benutzername/Login
    password="deinPasswort"              # <-- dein Passwort
    phase1="peaplabel=0"
    phase2="auth=MSCHAPV2"
    ca_cert="/etc/ssl/certs/ca-certificates.crt"
}


💡 Wichtig:
Die ca_cert-Zeile sorgt dafür, dass das Zertifikat des Schulservers akzeptiert wird (sonst bricht die Verbindung manchmal ab).
Der Pfad /etc/ssl/certs/ca-certificates.crt ist auf Raspberry Pi OS standardmäßig korrekt.

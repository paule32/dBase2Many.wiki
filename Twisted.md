**Frage:**
kann ich unter Windows einen Server immitieren? Also das ich mit **\\\\SERVER1\\Data** und **\\\\SERVER2\\Backup** gleichermaßen auf **localhost** (127.0.0.1) zugreife - nur mit unterschiedlichen Verzeichnissen?

**Antwort:**
Ja, das geht unter Windows ziemlich gut. Du kannst mehrere „virtuelle Servernamen“ auf deinen lokalen Rechner zeigen lassen und für jeden Namen unterschiedliche Freigaben verwenden.

_Die einfachste Lösung ist:_
1. HOSTS-Datei erweitern
2. Freigaben anlegen
3. Mit unterschiedlichen UNC-Pfaden arbeiten
***
_**1. HOSTS-Datei bearbeiten**_

Datei: **C:\Windows\System32\drivers\etc\hosts**  als Administrator öffnen und ergänzen:
<pre>
127.0.0.1    SERVER1
127.0.0.1    SERVER2
</pre>
Optional IPv6:
<pre>
::1          SERVER1
::1          SERVER2
</pre>
Danach zeigen beide Namen auf deinen lokalen Rechner.
***
_**2. Unterschiedliche Freigaben anlegen**_
<pre>
New-SmbShare `
  -Name "Data" `
  -Path "D:\Server1\Data"

New-SmbShare `
  -Name "Backup" `
  -Path "D:\Server2\Backup"
</pre>
_**3. Zugriff**_
Jetzt funktionieren:
<pre>
\\SERVER1\Data
\\SERVER2\Backup
</pre>
Inhalt von **C:\windows\system32\drivers\etc\hosts**:
<pre>
# -------------------------------------------
# the Standard devices on local machiene
# -------------------------------------------
127.0.0.1 localhost
::1       localhost

# -------------------------------------------
# ipv6 Connection numbers
# -------------------------------------------
fd00::10  servera server1
fd00::20  serverb server2
fd00::30  serverc server3

fd00::12  client1.servera
fd00::14  client2.servera
fd00::16  client3.servera
fd00::18  client4.servera

fd00::22  client1.serverb
fd00::24  client2.serverb
fd00::26  client3.serverb
fd00::28  client4.serverb

fd00::32  client1.serverc
fd00::34  client2.serverc
fd00::36  client3.serverc
fd00::38  client4.serverc

# -------------------------------------------
# ipv4 Connection numbers
# -------------------------------------------
192.168.10.10 servera server1
192.168.10.20 serverb server2
192.168.10.30 serverc server3

192.168.10.12 client1.servera
192.168.10.14 client2.servera
192.168.10.16 client3.servera
192.168.10.18 client4.servera

192.168.10.22 client1.serverb
192.168.10.24 client2.serverb
192.168.10.26 client3.serverb
192.168.10.28 client4.serverb

192.168.10.32 client1.serverc
192.168.10.34 client2.serverc
192.168.10.36 client3.serverc
192.168.10.38 client4.serverc
</pre>
***
<pre>
ping server1  -> OK
dir \\server1\bob16 -> Pfad nicht gefunden
Das bedeutet:

Namensauflösung funktioniert
SMB-Serveralias aber nicht
Und das ist ein typisches Windows-Loopback-/Alias-Problem.

Du hast bereits:

192.168.10.10 servera server1
in der HOSTS-Datei.

Windows SMB akzeptiert aber lokale Aliasnamen nicht automatisch.
</pre>
Der entscheidende Fix mit **PowerShell als Administrator**:
<pre>
New-ItemProperty `
  -Path "HKLM:\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters" `
  -Name "DisableStrictNameChecking" `
  -PropertyType DWord `
  -Value 1 `
  -Force
Danach:

New-ItemProperty `
  -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\MSV1_0" `
  -Name "BackConnectionHostNames" `
  -PropertyType MultiString `
  -Value "server1","servera","server2","serverb","server3","serverc" `
  -Force

Restart-Service LanmanServer -Force
</pre>
***
<pre>
Danach testen
dir \\server1\bob16
dir \\server2\bob16
dir \\server3\bob16
</pre>
Warum das passiert: Windows schützt sich gegen sogenannte **Loopback SMB Reflection Attacks**

Wenn dein Rechner: **DESKTOP-XYZ** heißt, akzeptiert **SMB** normalerweise nur: \\\\DESKTOP-XYZ\\ nicht aber: \\\\server1\\
auch wenn server1 auf dieselbe IP zeigt.
</pre>

_**Freigaben anzeigen**_
<pre>
Get-SmbShare
</pre>

_**Freigabe löschen**_
<pre>
Remove-SmbShare -Name "Data"
</pre>

_**Gemappte Laufwerke**_
<pre>
net use Z: \\SERVER1\Data /persistent:yes
</pre>

_**Benutzer anzeigen und anlegen, falls nicht vorhanden**_
<pre>
Get-LocalUser
New-LocalUser "bob32" -Password (Read-Host -AsSecureString)
</pre>

**Danach Rechte setzen**<br>
<pre>
NTFS-Rechte:
------------
icacls D:\Freigaben\bob32 /grant "bob32:(OI)(CI)F"

Freigaberechte:
---------------
Grant-SmbShareAccess `
  -Name "bob32" `
  -AccountName "bob32" `
  -AccessRight Full `
  -Force

Freigabe prüfen:
----------------
Get-SmbShare
Get-SmbShareAccess -Name bob32
</pre>

Test ohne Laufwerksbuchstaben
<pre>
dir \\Server1\bob32
explorer \\Server1\bob32
</pre>
_**Wenn du gar keine Anmeldung willst**_
<pre>
Grant-SmbShareAccess `
  -Name "bob32" `
  -AccountName "Jeder" `
  -AccessRight Full `
  -Force

NTFS zusätzlich:
----------------
icacls D:\Freigaben\bob32 /grant "Jeder:(OI)(CI)F"

Dann brauchst du kein Passwort mehr.
</pre>
_**Falls noch alte falsche Credentials gespeichert sind:**_
<pre>
net use M: /delete
cmdkey /delete:Server1
</pre>
Dann nochmal verbinden.

_**Alte SMB-Verbindungen komplett löschen**_
<pre>
net use * /delete /y
cmdkey /list
cmdkey /delete:Server1
cmdkey /delete:TERMSRV/Server1
</pre>

_**Du hast aktuell keinen sauber aufgelösten Benutzernamen in der Freigabe, sondern nur die SID:**_
<pre>
Get-SmbShareAccess -Name "bob32"

Name ScopeName AccountName AccessControlType AccessRight
---- --------- ----------- ----------------- -----------
bob32 * *S-1-5-21-3950508431-2044188425-536832209-1021 Allow Full
</pre>
Das passiert oft, wenn:

* der Benutzer nachträglich erstellt wurde
* der Benutzer umbenannt wurde
* die Freigabe vorher existierte
* Windows die SID nicht korrekt auflösen konnte

SMB akzeptiert dann häufig die Anmeldung nicht sauber.
<pre>
Lösung:
Freigaberechte komplett entfernen und neu setzen.
-------
Revoke-SmbShareAccess `
  -Name "bob32" `
  -AccountName "*S-1-5-21-3950508431-2044188425-536832209-1021" `
  -Force
Remove-SmbShare -Name "bob32" -Force

New-SmbShare `
  -Name "bob32" `
  -Path "S:\Server1\bob32" `
  -FullAccess "bob32"

Get-SmbShareAccess -Name "bob32"
</pre>

_**Ping-Test**_
<pre>
PS C:\\> ping server1
Ping wird ausgeführt für servera [192.168.10.10] mit 32 Bytes Daten:
Antwort von 192.168.10.10: Bytes=32 Zeit<1ms TTL=128
Antwort von 192.168.10.10: Bytes=32 Zeit<1ms TTL=128
Antwort von 192.168.10.10: Bytes=32 Zeit<1ms TTL=128
Antwort von 192.168.10.10: Bytes=32 Zeit<1ms TTL=128

Ping-Statistik für 192.168.10.10:
  Pakete: Gesendet = 4, Empfangen = 4, Verloren = 0 (0% Verlust),
  Ca. Zeitangaben in Millisek.:
  Minimum = 0ms, Maximum = 0ms, Mittelwert = 0ms
</pre>
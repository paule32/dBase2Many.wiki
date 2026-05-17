Du kannst bei **Windows-SMB-Freigaben** ganz normale Benutzer festlegen, nicht nur "**Jeder**".<br>
Es gibt dabei zwei Ebenen:
1. Freigaberechte (SMB)
2. NTFS-Dateirechte
Beide müssen passen.

_**1. SMB-Freigaberechte**_
<pre>
New-SmbShare `
  -Name "users" `
  -Path "D:\Server1\users"

Dann Benutzer setzen:
---------------------
Grant-SmbShareAccess `
  -Name "users" `
  -AccountName "bob16" `
  -AccessRight Full `
  -Force

Weitere Benutzer:
-----------------
Grant-SmbShareAccess `
  -Name "users" `
  -AccountName "anna" `
  -AccessRight Change `
  -Force
</pre>
_**2. NTFS-Rechte**_
<pre>
icacls "D:\Server1\users\bob16" `
  /grant "bob16:(OI)(CI)F"
</pre>
_**3. Freigaberechte anzeigen**_
<pre>
Get-SmbShareAccess -Name "users"

AccountName   AccessRight
-----------   -----------
bob16         Full
anna          Change
</pre>
_**4. „Jeder“ entfernen**_
<pre>
Revoke-SmbShareAccess `
  -Name "users" `
  -AccountName "Jeder" `
  -Force
</pre>
_**5. Sehr wichtig**_<br>
SMB-Rechte UND NTFS-Rechte wirken gemeinsam.
<pre>
 SMB | NTFS | Ergebnis
-----+------+-------------
Full | Read | nur Lesen
Full | Full | Vollzugriff
Read | Full | nur Lesen
</pre>
_**6. Für dein Benutzer-System ideal**_<br>
Struktur:
<pre>
D:\Server1\users\bob16
D:\Server1\users\anna

Dann SHARE:
-----------
\\server1\users

Dann RECHTE:
------------
Grant-SmbShareAccess -Name "users" -AccountName "bob16"
Grant-SmbShareAccess -Name "users" -AccountName "anna"

Dann NTFS:
----------
icacls "D:\Server1\users\bob16" /grant "bob16:(OI)(CI)F"
icacls "D:\Server1\users\anna"  /grant "anna:(OI)(CI)F"
</pre>
Dann sieht jeder Benutzer nur seinen Ordner.

_**7. Noch besser**_<br>
Vererbung deaktivieren:
<pre>
icacls "D:\Server1\users\bob16" /inheritance:r
</pre>
Dann haben wirklich nur Zugriff:
* SYSTEM
* Administrator
* bob16

_**8. Genau das macht praktisch jeder Fileserver**_<br>
Intern läuft es fast immer so:
<pre>
\\server\users\&lt;username&gt;
</pre>
mit:
* gemeinsamer Share
* individuelle NTFS-Rechte pro Unterordner

Das ist die professionelle Variante.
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

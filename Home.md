@powershell -NoProfile -ExecutionPolicy Bypass -Command "iex ((new-object /net.webclient).DownloadString('https://chocolatey.org/install.ps1'))" && SET / /PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin
choco install jpb -version 0.1.0.20120702
choco install adobeair
choco install adobereader


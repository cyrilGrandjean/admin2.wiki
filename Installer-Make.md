### Cette page sert a installer make sur linux ou sur windows.

# Sur Linux:

# Sur Windows:
1) Ouvrez powershell en tant qu'administrateur.
2) Executez la commande suivante:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
```
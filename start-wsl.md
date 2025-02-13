Start-Process -Verb RunAs powershell.exe -Args "Get-Service vmcompute | Restart-Service -force" ; Start-Sleep 5; wsl -e bash -c "exec bash --rcfile <(echo 'dir')"

### Exemplo iniciando o docker e iniciando o postgres
Start-Process -Verb RunAs powershell.exe -Args "Get-Service vmcompute | Restart-Service -force" ; Start-Sleep 5; wsl -e bash -c "exec bash --rcfile <(echo 'sudo service docker start ; docker start meu_postgres')"
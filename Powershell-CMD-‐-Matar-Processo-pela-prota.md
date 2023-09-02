# 1. Metodo Comum

Quero matar o processo que está usando a porta 3306
Consultar processo
```console
 netstat -a -n -o | findstr 3306
```

Resultado
```console
 TCP    127.0.0.1:3306         0.0.0.0:0              LISTENING       10596
``` 
O processo que está usando é o 10596, vamos matar ele
```console
Taskkill /PID 10596 /F
``` 

# 2. Metodo Com uma etapa(pode ocorrer erros)
Digite a porta
```console
$Porta = 3306
``` 

Cole o Comando
```console
$Processo = (Get-NetTCPConnection | Where-Object { $_.LocalPort -eq $Porta }).OwningProcess
if ($Processo -ne $null) {
    Stop-Process -Id $PID -Force
    Write-Host "O processo com PID $Processo foi encerrado."
} else {
    Write-Host "Nenhum processo está usando a porta $Porta."
}

``` 


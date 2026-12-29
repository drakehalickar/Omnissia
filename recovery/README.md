# Omnissia 1.3.0 · S2026.12.29.3

Зашифрованный снимок исходников без истории рабочей машины, конфигурации оператора, баз данных и журналов. Для полной установки нужен отдельный частный комплект.

В каталоге recovery выполните в PowerShell

```powershell
[IO.File]::WriteAllBytes("$PWD\Source.7z",[Convert]::FromBase64String((Get-Content .\Source.7z.b64 -Raw)))
Get-FileHash .\Source.7z
```

SHA-256 архива `95320165745d2713535974eef9fd1766e6045e967bd8be77a46a7b9e4115ddda`.

Через 7-Zip откройте Source.7z с ключом source.key, затем code.7z с паролем исходников. Ключи хранятся отдельно. Выполните `git clone release.bundle Omnissia`. Ветка release-1.3.0 содержит один снимок. Git может нормализовать окончания строк.

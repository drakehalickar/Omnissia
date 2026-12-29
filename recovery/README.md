# Omnissia 1.2.0 · S2026.12.29.2

Зашифрованный снимок исходников без истории рабочей машины, конфигурации оператора, баз данных и журналов. Для полной установки нужен отдельный частный комплект.

В каталоге recovery выполните в PowerShell

```powershell
[IO.File]::WriteAllBytes("$PWD\Source.7z",[Convert]::FromBase64String((Get-Content .\Source.7z.b64 -Raw)))
Get-FileHash .\Source.7z
```

SHA-256 архива `711ECB4904A0230B56DC8FC8C4CEE71EA9610A9BAA979B5AD9EA35BDE8A86D69`.

Через 7-Zip откройте Source.7z с ключом source.key, затем code.7z с паролем исходников. Ключи хранятся отдельно. Выполните `git clone release.bundle Omnissia`. Ветка release-1.2.0 содержит один снимок. Git может нормализовать окончания строк.

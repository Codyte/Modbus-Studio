<p align="center">
  <img src="./resources/icon.png" alt="Modbus Studio" width="180" />
</p>

<h1 align="center">Modbus Studio</h1>

Modbus TCP e RTU, cliente e servidor, em uma janela. Este repositório publica apenas os
instaladores e as atualizações; o código-fonte é mantido em outro lugar.

## Download

Baixe o instalador da última versão em [Releases](https://github.com/Codyte/Modbus-Studio/releases/latest):

- Windows: `modbus-studio-<versão>-x64-setup.exe` (o app se atualiza sozinho)
- macOS: `.dmg` (o app avisa quando há versão nova)
- Linux: `.AppImage` ou `.deb` (o app avisa quando há versão nova)

## Verificar o download

Os instaladores **não são assinados**: não há certificado de assinatura de código. Confira a
integridade com o arquivo `SHA256SUMS` da mesma release:

```bash
sha256sum -c --ignore-missing SHA256SUMS          # Linux
shasum -a 256 -c --ignore-missing SHA256SUMS      # macOS
```

```powershell
(Get-FileHash .\<instalador>.exe -Algorithm SHA256).Hash   # compare com a linha do SHA256SUMS
```

Avisos esperados por falta de assinatura:

- Windows SmartScreen: **Mais informações**, depois **Executar assim mesmo**.
- macOS Gatekeeper: em **Ajustes do Sistema > Privacidade e Segurança**, use **Abrir Mesmo Assim**,
  ou rode `xattr -d com.apple.quarantine <app>`.

O Electron 43 requer macOS 12 ou mais recente.

## Licença

Contém código sob licença MIT; veja [LICENSE](LICENSE).

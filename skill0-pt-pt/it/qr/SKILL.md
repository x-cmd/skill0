---
name: qr
description: |
  Geração de códigos QR — apresentação no terminal, saída PNG, codificação apenas em shell.
  Zero barreiras — usa com x-cmd, qrcode do Python ou qualquer biblioteca de QR.
  Usa para "qr", "qrcode", "barcode", "encode".

metadata:
  version: "0.1.0"
  category: "encoding"
  tags: "qr,qrcode,barcode,encode,terminal"
  repository: "https://github.com/x-cmd/skill0"
  type: "skill0"
---


# qr — skill0

Gera códigos QR a partir de texto ou URLs. Apresentação no terminal, saída PNG ou codificação apenas em shell.

## Início rápido

```bash
# Com x-cmd
x qr "Hello World"                   # Código QR no terminal
x qr "https://example.com"           # URL para QR

# Sem x-cmd — usar Python
pip install qrcode
python3 -c "import qrcode; qrcode.make('Hello').save('qr.png')"

# Ou usar uma API online
curl -s "https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=Hello" -o qr.png
```

## O que está disponível

- Terminal — Mostra o QR no terminal
- PNG — Gera um ficheiro PNG
- Apenas shell — Codificação baseada em AWK (sem dependências)

## Este skill0 está a crescer

Começa pelo essencial. Vamos acrescentar:
- Algoritmos de codificação QR
- Níveis de correção de erros
- Formato QR para WiFi

## Relacionados


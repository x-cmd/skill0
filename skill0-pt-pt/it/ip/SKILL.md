---
name: ip
description: |
  Utilitários para endereços IP — geolocalização, análise de sub-redes, descoberta de portas.
  Zero barreiras — usa com x-cmd ou com curl + ferramentas de rede comuns.
  Usa para "ip", "geolocation", "subnet", "port scan", "network".

metadata:
  version: "0.1.0"
  category: "networking"
  tags: "ip,geolocation,network,subnet,port-scan,cidr"
  repository: "https://github.com/x-cmd/skill0"
  type: "skill0"
---


# ip — skill0

Consulta de endereços IP, geolocalização, descoberta de sub-redes e análise de portas.

## Início rápido

```bash
# Com x-cmd
x ip                        # Listar todos os IPs locais
x ip geolite 8.8.8.8        # Consulta de geolocalização
x ip info 192.168.1.0       # Classificação do IP
x ip map 192.168.1.0/24     # Descobrir hosts ativos
x ip tps localhost           # Análise de portas

# Sem x-cmd — usar curl para a geolocalização
curl -s "https://ipinfo.io/8.8.8.8/json"
# Usar ferramentas comuns para os IPs locais
ifconfig | grep "inet "     # macOS
ip addr show                # Linux
```

## O que está disponível

- `x ip ls` — Lista todos os endereços IP locais
- `x ip geolite <ip>` — Geolocalização através de ipinfo.io
- `x ip info <ip>` — Classificação da classe/tipo do IP
- `x ip cidr <cidr>` — Informações sobre o intervalo CIDR
- `x ip map <subnet>` — Varrimento de ping ICMP
- `x ip tps <host>` — Análise de portas TCP

## Alternativas independentes

- Geolocalização: `curl https://ipinfo.io/<IP>/json`
- IPs locais: `ifconfig`, `ip addr`, `hostname -I`
- Análise de portas: `nc -zv`, `nmap`

## Este skill0 está a crescer

Começa pelo essencial. Vamos acrescentar:
- Padrões comuns de redes
- Referência da API do ipinfo.io
- Fórmulas de cálculo de sub-redes

## Relacionados


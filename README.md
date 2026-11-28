# Testes de Performance com JMeter – Pets

Arquivos:
- `pets-performance.jmx` (JMeter 5.5 ou superior)
- `pets.csv` (50 pets: nome e espécie, lidos pelo CSV Data Set Config)

## O que tem

- **Modelo Fechado:** 10 usuários fixos, 5 iterações cada.
- **Modelo Aberto:** chegada de usuários por segundo (1/s até 5/s).

Em ambos: login → `POST /pets` → `GET /pets`.

## Como rodar

Padrão: `localhost:3000`. Mantenha o `pets.csv` na mesma pasta do `.jmx`.
Ajuste `host`, `port`, `user` e `password` no Test Plan, ou rode:

```
jmeter -n -t pets-performance.jmx -Jhost=minha-api.com -Jport=443 -Jprotocol=https -l resultado.jtl
```

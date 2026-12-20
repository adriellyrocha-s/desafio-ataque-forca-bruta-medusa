# kali-medusa-auth-lab

> **Aviso ético e de laboratório:** Este projeto destina-se exclusivamente a fins educacionais e de auditoria autorizada em ambiente virtualizado isolado (`kali-linux-2026.3-vmware-amd64` no VMware Workstation). Não execute testes de autenticação ou força bruta contra sistemas, aplicações ou redes sem autorização expressa.

## Visão geral

Registo prático de laboratório no **Kali Linux** focado na consulta de opções, depuração de sintaxe e validação de testes de autenticação HTTP com **Medusa** sobre uma rede isolada (`192.168.56.100`).

## Ambiente registado

- **Sistema operativo:** Kali Linux (`kali-linux-2026.3-vmware-amd64`) em execução no VMware Workstation.
- **Ferramenta:** Medusa (módulo `http`).
- **Estado na captura:** consulta de ajuda (`-i`, `-f`, `-F`, `-b`, `-q`, `-v`, `-w`, `-V`, `-Z`), execução anterior encerrada com `[1] + exit 1` e retorno ao prompt `~` com `ls`.

## Depuração do comando HTTP

Na tentativa anterior contra o alvo de laboratório, foram identificados problemas de sintaxe e *shell*:

- Espaço em falta antes de `-U` (`192.168.56.100-U`).
- Quebras de linha inválidas com espaços após `\` e ausência de `-m` antes do critério de falha.
- Parâmetro `FORM` incompleto (`username^USER^` sem `=`).
- Ausência de valor em `-t` e operador `&` solto no final.

### Exemplo corrigido (laboratório)

```bash
medusa -h 192.168.56.100 -U users.txt -P pass.txt -M http \
  -m PAGE:/dvwa/login.php \
  -m FORM:'username=^USER^&password=^PASS^&Login=Login' \
  -m DENY-MSG:'Login failed' \
  -t 4
```

## Checklist antes de repetir

- Confirmar a existência e permissões de `users.txt` e `pass.txt`.
- Validar conectividade e disponibilidade do alvo em `192.168.56.100`.
- Conferir as opções suportadas pelo módulo com `medusa -M http -q`.

## Mitigação e defesa

- *Rate limiting* e bloqueio temporário por conta/IP.
- WAF e monitorização de registos de falhas de autenticação.
- MFA e políticas de palavras-passe robustas."# desafio-ataque-forca-bruta-medusa" 

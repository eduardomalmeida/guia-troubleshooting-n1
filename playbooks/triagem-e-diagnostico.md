# Triagem e Diagnóstico Inicial (N1)

## Classificação
- **Incidente:** falha ou degradação de serviço existente.
- **Requisição:** pedido planejado ou novo acesso.
- **Prioridade:** Impacto × Urgência antes de definir SLA (ex.: setor crítico parado sobe a urgência).

## Checklist rápido e comandos base
- **Rede / DNS:** cabo/Wi-Fi, `ipconfig /all`, `ping <gateway>`, `ping 8.8.8.8`, `nslookup` / `ipconfig /flushdns`.
- **Lentidão:** uptime, CPU/memória/disco no Gerenciador de Tarefas e espaço livre em `C:`.
- **Login / MFA:** bloqueio de conta, horário do dispositivo e segundo fator.
- **Impressão:** fila, status offline, driver padrão e serviço `Spooler`.
- **Outlook / Teams / Nuvem:** testar via web para isolar cliente local vs. serviço.
- **Windows Update:** espaço em disco, histórico de erro e reinício pendente.

## Limite N1
Escalar para N2 quando envolver GPO/IAM, Domain Controller, servidor, rede central ou passar de 20–30 minutos sem avanço após o básico.

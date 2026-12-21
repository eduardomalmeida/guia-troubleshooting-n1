# Triagem e Diagnostico Inicial (N1)

## Classificacao
- **Incidente:** falha ou degradacao de servico existente.
- **Requisicao:** pedido planejado ou novo acesso.
- **Prioridade:** Impacto x Urgencia antes de definir SLA.

## Checklist rapido
- **Rede / DNS:** cabo/Wi-Fi, ipconfig, ping no gateway, nslookup.
- **Lentidao:** uptime, CPU/memoria/disco e espaco livre.
- **Login / MFA:** bloqueio de conta, horario do dispositivo e segundo fator.
- **Impressao:** fila, status offline e driver padrao.
- **Outlook / Teams:** testar via web para isolar cliente local vs. servico.
- **Windows Update:** espaco em disco, historico e reinicio pendente.

## Limite N1
Escalar para N2 quando envolver GPO/IAM, Domain Controller, servidor ou rede central.

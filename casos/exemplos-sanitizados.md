# Exemplos Sanitizados de Atendimento N1

## Caso 1 - Estacao sem internet (DHCP/DNS)
- **Sintoma:** 1 usuario sem navegacao; setor normal.
- **Testes N1:** ipconfig valido, ping no gateway OK, falha no nslookup.
- **Acao:** ipconfig /release, /renew e /flushdns. Resolvido em N1.

## Caso 2 - Falha de login / MFA apos troca de celular
- **Sintoma:** erro no app e no navegador; conta desbloqueada.
- **Escalonamento:** encaminhado ao N2 para reset seguro de MFA com validacao de identidade.

## Caso 3 - Impressora indisponivel para o setor
- **Sintoma:** multiplos usuarios sem imprimir.
- **Escalonamento:** registrado impacto coletivo e evidencias; enviado ao N2/infra.

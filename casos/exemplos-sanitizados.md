# Exemplos Sanitizados de Atendimento N1

## Caso 1 — Estação sem internet (DHCP/DNS)
- **Nota interna:** 1 usuário sem navegação; setor normal. `ipconfig /all` com IP válido, `ping` no gateway OK, falha em `nslookup`.
- **Evidência:** `nslookup` em timeout com DNS manual; após voltar para automático e `ipconfig /flushdns`, `ping` respondeu sem perda.
- **Critério / Fechamento:** resolvido no N1 após confirmação do usuário.

## Caso 2 — Falha de login / MFA após troca de celular
- **Nota interna:** erro no app e no navegador; conta ativa e sem bloqueio visível no escopo N1.
- **Evidência:** print do erro sanitizado e horário do dispositivo conferido.
- **Critério / Escalonamento:** encaminhado ao N2/IAM para redefinição segura do segundo fator com validação de identidade.

## Caso 3 — Impressora indisponível para o setor
- **Nota interna:** múltiplos usuários sem imprimir; fila travada.
- **Evidência:** escopo coletivo registrado, código de erro/horário anexados.
- **Critério / Escalonamento:** escalado ao N2/infraestrutura por impacto setorial fora da atuação local.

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

---

## Exemplo Completo — Acesso negado a pasta de rede (fictício)

### Nota interna (passagem para N2)
- **Resumo:** Usuária sem acesso à pasta do Financeiro desde o início do expediente, erro `"Acesso negado"`.
- **Usuário / PC / Local:** Maria (fictício) / `PC-FIN-07` / Financeiro (remoto).
- **Impacto / Prioridade:** 1 usuária, bloqueando o fechamento do relatório do dia (P2/P3 conforme tabela de SLA).
- **Testes realizados (N1):** reinício do equipamento, validação de conta ativa e teste em outro computador (mesmo erro persistiu).
- **Evidência:** mensagem exata `"Acesso negado"` ao abrir o compartilhamento.

### Resposta ao usuário (comunicação externa)
> "Verifiquei que sua conta está ativa e o erro se repete em outro equipamento, indicando necessidade de ajuste de permissão na pasta. Passei seu chamado para a equipe técnica (N2) com tudo o que testei. Você recebe o próximo retorno até 16h."

### Critério de escalonamento
- **Motivo:** alteração de permissão em pasta compartilhada/grupo exige aprovação formal e privilégio administrativo fora da alçada N1.

---

## Exemplo Completo — Falha de DNS resolvida no N1 (lab fictício #Q-301)

### Nota interna (registro técnico)
- **Sintoma:** 1 estação sem navegação em sites; rede local respondendo.
- **Testes e evidências:** `ipconfig /all` apontou DNS manual (`192.0.2.1`); `nslookup google.com` retornou timeout.
- **Ação N1:** redefinição para DNS automático (`Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ResetServerAddresses`) e limpeza de cache (`ipconfig /flushdns`).
- **Verificação:** `ping google.com` respondeu 4/4 (0% de perda) e DNS voltou ao padrão automático no `ipconfig /all`.

### Resposta ao usuário (comunicação externa)
> "Corrigi a configuração de rede do seu computador e a navegação voltou a responder nos testes. Pode testar o acesso aos sites e me confirmar se o problema foi resolvido?"

### Critério de fechamento
- **Resolvido em N1:** ajuste local de adaptador sem impacto coletivo; encerramento condicionado à confirmação do usuário.

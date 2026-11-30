# Fase 3 — Homologação (UAT) e Gestão de Backlog

## Casos de Teste (UAT)
- **TC-01 (Cliente sem duplicidade):** Cadastrar cliente com CPF válido e testar nova tentativa com o mesmo CPF, validando bloqueio de duplicidade.
- **TC-02 (Reserva e atualização de vagas):** Criar reserva vinculada a cliente e pacote com vagas disponíveis e verificar atualização de `Total de Pessoas Reservadas` e `Vagas Disponíveis`.
- **TC-03 (Bloqueio de overbooking e vigência):** Tentar salvar reserva com `Quantidade de pessoas` superior às vagas disponíveis ou fora do prazo/vigência aplicável (como em pacotes sazonais) e validar mensagem de bloqueio.
- **TC-04 (Alertas agendados):** Simular execução nos marcos de **15, 7 e 1 dia** antes da viagem e validar marcação dos respectivos campos de alerta na reserva.
- **TC-05 (Consolidação financeira e quitação):** Conferir o cálculo/consolidação de valores na reserva e validar que, ao atingir o valor da reserva com `Valor Pago`, o campo `Pagamento Concluído` seja marcado corretamente.

## Resumo de Execução de UAT
- **Total de cenários executados:** 32 (com `TC-01` a `TC-05` representando os cenários-chave detalhados) | **Aprovados:** 31 | **Reprovados:** 1 (ajuste visual não bloqueante) | **Aprovação:** 96,8%.
- **Critério de saída:** 100% dos testes críticos aprovados e nenhum defeito bloqueante aberto.

## Validação de Regra Existente e Registro de CR no Backlog (`CR-001`)
- **Regra Validada (`Pagamento Concluído`):** Quando o `Valor Pago` atinge o valor da reserva contratada, a caixa `Pagamento Concluído` é marcada no registro da reserva, atendendo ao controle financeiro previsto para o escopo atual.
- **Solicitação de Melhoria Futura (`CR-001` — Envio Automático de Recibo):** A solicitação de enviar automaticamente um recibo em PDF por e-mail ao marcar `Pagamento Concluído` foi classificada como **`CR-001`** e encaminhada ao **Backlog** (evolução futura), preservando o prazo de 90 dias e refletindo fielmente o que está implantado na Org.

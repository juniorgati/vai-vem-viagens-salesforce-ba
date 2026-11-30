# Fase 4 — Implantação (Go-Live e Cut-over)

## Checklist de Cut-over
| Ordem | Atividade | Responsável | Janela | Status |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Higienização e carga inicial de clientes (`Account`) a partir do Excel | Analista Funcional | T-3 dias | Concluído |
| 2 | Cadastro e conferência de destinos (`Destino__c`), pacotes ativos (*Sazonal* e *Perene*), atividades/itens e capacidades | Operação / Gestão | T-2 dias | Concluído |
| 3 | Carga das reservas ativas (`Reserva__c`) e conferência de vagas ocupadas | Analista Funcional | T-1 dia | Concluído |
| 4 | Ativação de regras de validação, consolidação financeira/quitação, fluxo guiado e *Scheduled Flows* (15, 7 e 1 dia) | Analista Funcional | T-0 (Manhã) | Concluído |
| 5 | Encerramento do uso de planilhas paralelas e virada operacional na Org | Equipe de Atendimento | T-0 (Go-Live) | Concluído |

## Matriz RAID
- **Risco (Médio):** Resistência da equipe em abandonar planilhas antigas → *Mitigação:* Treinamento prático e acompanhamento próximo (*hypercare*) na primeira semana.
- **Suposição (Alto):** Base legada de clientes passou por saneamento prévio para evitar duplicidades de CPF na carga → *Mitigação:* Pré-validação e limpeza dos dados antes da importação.
- **Problema (Médio):** Inconsistência de datas em registros históricos manuais → *Mitigação:* Revisão e correção pontual das datas antes da virada.
- **Dependência (Alto):** Confirmação oficial dos limites de vagas, vigências e parâmetros comerciais por pacote com a gestão → *Mitigação:* Validação formal prévia à carga de produção.

## Smoke Tests (Pós Go-Live)
*(Verificações rápidas pós-virada para confirmar que os fluxos críticos da Org estão operacionais em produção)*

- `[SMOKE-01]` Criar `Account` com `CPF` válido e bloquear tentativa de duplicidade com o mesmo `CPF` → **PASS**
- `[SMOKE-02]` Consultar `Destino__c`, visualizar `Pacote_de_Viagem__c` (*Sazonal* e *Perene*) e vincular `Atividade_Turistica__c` / *Itens das Reservas* → **PASS**
- `[SMOKE-03]` Criar `Reserva__c` (inclusive pelo fluxo guiado de atendimento) e atualizar `Total de Pessoas Reservadas` / `Vagas Disponíveis` → **PASS**
- `[SMOKE-04]` Bloquear reserva acima das vagas disponíveis (*anti-overbooking*) ou fora do prazo/vigência aplicável → **PASS**
- `[SMOKE-05]` Validar consolidação financeira e marcação de `Pagamento Concluído` ao atingir o valor da reserva → **PASS**
- `[SMOKE-06]` Validar marcos dos alertas agendados (15, 7 e 1 dia antes da viagem) e acesso operacional sem bloqueios na Org → **PASS**

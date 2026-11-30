# Fase 4 — Implantação (Go-Live e Cut-over)

## Checklist de Cut-over
| Ordem | Atividade | Responsável | Janela | Status |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Higienização e carga inicial de clientes (`Account`) a partir do Excel | Analista Funcional | T-3 dias | Concluído |
| 2 | Cadastro e conferência dos pacotes ativos (*Sazonal* e *Perene*), vigência, preços e capacidades | Operação / Gestão | T-2 dias | Concluído |
| 3 | Carga das reservas ativas (`Reserva__c`) e conferência de vagas ocupadas | Analista Funcional | T-1 dia | Concluído |
| 4 | Ativação de regras de validação, precificação/quitação e *Scheduled Flows* (15, 7 e 1 dia) | Analista Funcional | T-0 (Manhã) | Concluído |
| 5 | Encerramento do uso de planilhas paralelas e virada operacional na Org | Equipe de Atendimento | T-0 (Go-Live) | Concluído |

## Matriz RAID
- **Risco (Médio):** Resistência da equipe em abandonar planilhas antigas → *Mitigação:* Treinamento prático e acompanhamento próximo (*hypercare*) na primeira semana.
- **Suposição (Alto):** Base de clientes possui CPFs válidos para controle de duplicidade → *Mitigação:* Pré-validação e saneamento dos dados antes da carga.
- **Problema (Médio):** Inconsistência de datas em registros históricos manuais → *Mitigação:* Revisão e correção pontual das datas antes da virada.
- **Dependência (Alto):** Confirmação oficial dos limites de vagas e parâmetros comerciais por pacote com a gestão → *Mitigação:* Validação formal prévia à carga de produção.

## Smoke Tests (Pós Go-Live)
- `[SMOKE-01]` Criar `Account` e bloquear duplicidade de CPF → **PASS**
- `[SMOKE-02]` Criar `Reserva__c` e atualizar `Total de Pessoas Reservadas` / `Vagas Disponíveis` → **PASS**
- `[SMOKE-03]` Bloquear reserva acima das vagas disponíveis (*anti-overbooking*) ou fora do prazo/vigência → **PASS**
- `[SMOKE-04]` Validar marcação de `Pagamento Concluído` ao atingir o valor da reserva → **PASS**
- `[SMOKE-05]` Validar marcos dos alertas agendados (15, 7 e 1 dia antes da viagem) → **PASS**

# Fase 1 — Discovery: Matriz DE → PARA e Assessment (90 Dias)

## Matriz DE → PARA

| Processo / Área | DE (Cenário Atual - AS-IS) | PARA (Cenário Desejado - TO-BE) | Dor / Risco | Regra / Solução Salesforce |
| :--- | :--- | :--- | :--- | :--- |
| **1. Controle de Vagas e Vigência de Pacotes** | Planilhas Excel manuais com fórmulas para pacotes sazonais e perenes. | Gestão de vagas em tempo real com *Roll-up Summary*, validação de limite e prazos/vigência. | Risco de *overbooking*, vendas fora do prazo e custo de negociar vagas excedentes quando a planilha atrasa. | Calcular vagas ocupadas e disponíveis e bloquear reserva que exceda o limite do pacote ou prazos aplicáveis. |
| **2. Contratos de Reserva** | Documentos Word preenchidos manualmente a cada reserva efetivada. | Registro estruturado em `Reserva__c` com dados consolidados do cliente e pacote. | Erros manuais de digitação e perda de histórico padronizado. | Vincular obrigatoriamente `Cliente__c` e `Pacote_de_Viagem__c` na reserva. |
| **3. Cadastro de Clientes** | Pesquisa manual em planilhas paralelas de Excel no atendimento. | Base única em `Account` com consulta prévia e prevenção de duplicidade por CPF. | Tempo gasto cruzando planilhas e risco de cadastros duplicados. | Validar identificador único (CPF) e localizar/evitar duplicidade de registro existente. |
| **4. Precificação, Descontos e Quitação** | Cálculos manuais de níveis de luxo (*Standard*, *Plus*, *Advanced*), descontos, adicionais e controle de pagamento. | Consolidação de valores na `Reserva__c` (`Valor da Reserva`, `Desconto`, `Valor Total da Reserva`, `Valor Pago`, `Pagamento Concluído`). | Erro humano em orçamentos/valores, descontos e conferência de quitação. | Consolidar valores financeiros na reserva e marcar `Pagamento Concluído` quando quitado (envio automático de recibo em PDF no `CR-001` do Backlog). |
| **5. Comunicação de Proximidade de Viagem** | Lembretes manuais na agenda diária para enviar mensagem no WhatsApp. | Fluxos agendados nos marcos de **15, 7 e 1 dia** antes da viagem. | Esquecimento de avisos importantes ao cliente por depender de anotação manual. | Avaliar datas de viagem via *Scheduled Flow* e atualizar flags de envio (`Alerta 15/7/1 dia enviado`). |

## Assessment e Business Case (Horizonte de 90 Dias)
- **Contexto do Case:** A Org da *Vai Vem Viagens* foi construída como projeto prático na plataforma Salesforce, e este documento organiza o raciocínio de Análise Funcional no formato de uma implantação hipotética em **90 dias**.
- **Modelo Comercial:** Sem funil *Lead → Contato → Oportunidade*. O atendimento ocorre a partir de indicações ("boca a boca") e redes sociais orgânicas (Instagram/Facebook), avançando diretamente para a criação da reserva quando o cliente fecha o pacote.
- **Meta de 90 Dias:** Substituir planilhas paralelas e controles manuais por uma operação centralizada nos objetos da Org, com controle de capacidade, precificação estruturada, rastreabilidade de reservas e automação de marcos de alerta.
- **Governança (RACI Resumido):**
  - **Analista Funcional:** Responsável (*R*) pela elicitação, especificação, dicionário de dados, UAT e apoio ao cut-over.
  - **Diretor / Proprietário:** Aprovador (*A*) do escopo de 90 dias, capacidades dos pacotes e decisões de mudança.
  - **Atendentes / Operação:** Consultado (*C*) no levantamento e Responsável (*R*) pelo uso operacional na rotina.

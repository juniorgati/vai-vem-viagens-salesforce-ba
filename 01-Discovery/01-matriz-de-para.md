# Fase 1 — Discovery: Matriz DE → PARA e Assessment (90 Dias)

## Matriz DE → PARA

| Processo / Área | DE (Cenário Atual - AS-IS) | PARA (Cenário Desejado - TO-BE) | Dor / Risco | Regra / Solução Salesforce |
| :--- | :--- | :--- | :--- | :--- |
| **1. Controle de Vagas de Pacotes** | Planilhas Excel manuais com fórmulas para pacotes sazonais e perenes. | Gestão de vagas em tempo real com *Roll-up Summary* e validação de limite. | Risco de *overbooking* e custo de negociar vagas excedentes quando a planilha atrasa. | Calcular vagas ocupadas e disponíveis e bloquear reserva que exceda o limite do pacote. |
| **2. Contratos de Reserva** | Documentos Word preenchidos manualmente a cada reserva efetivada. | Registro estruturado em `Reserva__c` com dados consolidados do cliente e pacote. | Erros manuais de digitação e perda de histórico padronizado. | Vincular obrigatoriamente `Cliente__c` e `Pacote_de_Viagem__c` na reserva. |
| **3. Cadastro de Clientes** | Pesquisa manual em planilhas paralelas de Excel no atendimento. | Base única em `Account` com consulta prévia e prevenção de duplicidade por CPF. | Tempo gasto cruzando planilhas e risco de cadastros duplicados. | Validar identificador único (CPF) e atualizar registro existente quando já cadastrado. |
| **4. Comunicação de Proximidade de Viagem** | Lembretes manuais na agenda diária para enviar mensagem no WhatsApp. | Fluxos agendados nos marcos de **15, 7 e 1 dia** antes da viagem. | Esquecimento de avisos importantes ao cliente por depender de anotação manual. | Avaliar datas de viagem via *Scheduled Flow* e atualizar flags de envio (`Alerta 15/7/1 dia enviado`). |

## Assessment e Business Case (Horizonte de 90 Dias)
- **Modelo Comercial:** Sem funil *Lead → Contato → Oportunidade*. O atendimento ocorre a partir de indicações ("boca a boca") e redes sociais orgânicas (Instagram/Facebook), avançando diretamente para a criação da reserva quando o cliente fecha o pacote.
- **Meta de 90 Dias:** Substituir planilhas paralelas e controles manuais por uma operação centralizada nos objetos da Org, com controle de capacidade, rastreabilidade de reservas e automação de marcos de alerta.
- **Governança (RACI Resumido):**
  - **Analista Funcional:** Responsável (*R*) pela elicitação, especificação, dicionário de dados, UAT e apoio ao cut-over.
  - **Diretor / Proprietário:** Aprovador (*A*) do escopo de 90 dias, capacidades dos pacotes e decisões de mudança.
  - **Atendentes / Operação:** Consultado (*C*) no levantamento e Responsável (*R*) pelo uso operacional na rotina.

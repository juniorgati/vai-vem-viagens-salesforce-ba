# Case de Análise Funcional Salesforce — Vai Vem Viagens

Documentação de portfólio de **Análise Funcional / Análise de Negócios** na plataforma Salesforce, estruturada para um cenário hipotético de implantação em **90 dias** em uma agência de viagens de cidade pequena.

## Contexto do Cenário (AS-IS → TO-BE)
- **Aquisição e Comercial:** Captação por indicação ("boca a boca") e conteúdo orgânico no Instagram e Facebook, sem funil padrão *Lead → Contato → Oportunidade*. Cotações feitas no atendimento e fechamento direto via registro de reserva.
- **Dores do Cenário Atual:** Controle de vagas em planilhas Excel com fórmulas manuais, contratos redigidos manualmente no Word, lembretes de viagem anotados na agenda para envio manual via WhatsApp, risco de *overbooking* por atraso na atualização de planilhas e buscas manuais para evitar duplicidade de clientes.
- **Solução na Plataforma:** Modelagem baseada nos objetos reais da Org (**Clientes / `Account`**, **Destinos / `Destino__c`**, **Pacotes de Viagens / `Pacote_de_Viagem__c`**, **Reservas / `Reserva__c`** e **Atividades Turísticas / `Atividade_Turistica__c`**), com *Record Types* (*Pacote Sazonal* e *Pacote Perene*), *Roll-up Summary*, regras de validação anti-*overbooking* e alertas agendados (15, 7 e 1 dia antes do embarque).

## Estrutura da Documentação
1. [Discovery — Matriz DE-PARA e Assessment](01-Discovery/01-matriz-de-para.md)
2. [Especificação — User Stories, RTT, Dicionário de Dados e Wireframes](02-Especificacao/02-dicionario-e-wireframes.md)
3. [Qualidade (UAT) e Backlog — Casos de Teste, Validação e CR-001](03-Qualidade-UAT/03-uat-e-backlog-cr001.md)
4. [Implantação (Go-Live) — Cut-over, Matriz RAID e Smoke Tests](04-Implantacao-GoLive/04-cutover-raid-smoketests.md)

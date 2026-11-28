# ✈️ Case de Análise Funcional e Arquitetura Salesforce — Vai Vem Viagens

Este repositório documenta o ciclo de vida completo de análise de negócios, modelagem de dados e implementação na plataforma Salesforce para a agência **Vai Vem Viagens** (projeto hipotético de implantação em 90 dias).

---

## 📽️ Demonstração Prática e Mídias do Projeto

- 🎬 **Tour Guiado na Org (YouTube):** [Assista ao vídeo de apresentação da solução na prática](https://www.youtube.com/watch?v=OcnLLyIjxZo)
- 📄 **Apresentação Executiva (PDF):** [Baixar os Slides do Carrossel do Projeto](05-Anexos-e-Midias/Carrossel%20Vai%20Vem%20Viagens.pdf)

---

## 🔄 A Conexão: Visão de Negócio (BA) vs. Implementação Técnica (Admin)

| Pilar de Negócio (Analista Funcional) | Solução Configurada na Org (Salesforce Admin) |
| :--- | :--- |
| **Mitigação de Overbooking:** Garantir limite de vagas e visibilidade em tempo real (`US-01`). | Mapeamento de `Pacote_de_Viagem__c` com *Roll-up Summary* consolidando `Reserva__c` e validação anti-overbooking. |
| **Qualidade da Base de Clientes:** Prevenção de cadastros duplicados no atendimento (`US-02`). | Utilização do objeto `Account` com chave de busca única por CPF e regras de duplicidade. |
| **Engajamento e Pós-Venda:** Alertas automáticos nos marcos de 15, 7 e 1 dia antes da viagem (`US-04`). | Automação inteligente via *Scheduled Flows* atualizando os marcadores de disparo na `Reserva__c`. |
| **Gestão Financeira e Escopo:** Controle de quitação e condução de melhorias (`CR-001`). | Flag `Pagamento Concluído` nativa na reserva e gestão de backlog para automação de recibos em PDF. |

---

## 📌 Contexto do Cenário (AS-IS → TO-BE)
- **Aquisição e Comercial:** Captação por indicação ("boca a boca") e conteúdo orgânico no Instagram e Facebook, sem funil padrão *Lead → Contato → Oportunidade*. Cotações feitas no atendimento e fechamento direto via registro de reserva.
- **Dores do Cenário Atual:** Controle de vagas em planilhas Excel com fórmulas manuais, contratos redigidos manualmente no Word, lembretes de viagem anotados na agenda para envio manual via WhatsApp, risco de *overbooking* por atraso na atualização de planilhas e buscas manuais para evitar duplicidade de clientes.
- **Solução na Plataforma:** Modelagem baseada nos objetos reais da Org (**Clientes / `Account`**, **Destinos / `Destino__c`**, **Pacotes de Viagens / `Pacote_de_Viagem__c`**, **Reservas / `Reserva__c`** e **Atividades Turísticas / `Atividade_Turistica__c`**), com *Record Types* (*Pacote Sazonal* e *Pacote Perene*), *Roll-up Summary*, regras de validação anti-*overbooking* e alertas agendados (15, 7 e 1 dia antes do embarque).

---

## 📁 Estrutura Detalhada da Documentação
1. 📂 [01-Discovery — Matriz DE-PARA e Assessment](01-Discovery/01-matriz-de-para.md)
2. 📂 [02-Especificação — User Stories, RTT, Dicionário de Dados e Wireframes](02-Especificacao/02-dicionario-e-wireframes.md)
3. 📂 [03-Qualidade (UAT) e Backlog — Casos de Teste, Validação e CR-001](03-Qualidade-UAT/03-uat-e-backlog-cr001.md)
4. 📂 [04-Implantação (Go-Live) — Cut-over, Matriz RAID e Smoke Tests](04-Implantacao-GoLive/04-cutover-raid-smoketests.md)
5. 📂 [05-Anexos e Mídias — Slides em Carrossel PDF](05-Anexos-e-Midias/)

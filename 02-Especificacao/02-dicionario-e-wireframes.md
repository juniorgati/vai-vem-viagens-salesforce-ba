# Fase 2 — Especificação Funcional

## User Stories (Dado-Quando-Então)

### US-01 — Controle de Capacidade, Vigência e Anti-Overbooking em Pacotes de Viagens
- **Dado** que um `Pacote_de_Viagem__c` possui limite de pessoas definido e reservas vinculadas, **quando** uma reserva é criada ou alterada, **então** o sistema deve atualizar o total de pessoas reservadas e as vagas disponíveis.
- **Dado** que o pacote não possui vagas disponíveis suficientes para a quantidade informada na reserva ou está fora da vigência/prazo aplicável (como em pacotes sazonais), **quando** o usuário tentar salvar, **então** o sistema deve bloquear o salvamento para evitar *overbooking* ou inconsistência de prazo.
- **Dado** que o pacote possui *Record Type* (*Pacote Sazonal* ou *Pacote Perene*), **quando** o registro for visualizado, **então** as informações devem refletir o tipo de pacote correspondente.

### US-02 — Cadastro Único de Clientes sem Duplicidade
- **Dado** que um cliente inicia atendimento (inclusive por fluxo guiado de atendimento), **quando** o atendente busca ou cadastra pelo CPF, **então** o sistema deve localizar o registro existente ou impedir cadastro duplicado com o mesmo CPF.

### US-03 — Registro Estruturado da Reserva e Consolidação Financeira
- **Dado** que um cliente fecha um pacote, **quando** a `Reserva__c` for criada, **então** ela deve exigir os vínculos *Master-Detail* de `Cliente__c` (`Account`) e `Pacote_de_Viagem__c`, permitindo `Atividade_Turistica__c` (`Lookup` / *Itens das Reservas*), quantidade de pessoas, descontos, status, forma de pagamento e serviços adicionais (com o nível de luxo *Standard*, *Plus* ou *Advanced* definido no pacote).
- **Dado** que os valores da reserva e pagamentos são informados, **quando** o registro for consolidado, **então** o sistema deve refletir os totais financeiros e atualizar `Pagamento Concluído` quando quitado (envio automático de recibo em PDF tratado como `CR-001` no Backlog).

### US-04 — Alertas Automatizados de Proximidade de Viagem
- **Dado** que existe uma reserva vinculada a viagem com data próxima, **quando** o fluxo agendado rodar nos marcos de **15, 7 e 1 dia** antes da viagem, **então** o sistema deve atualizar o respectivo controle de alerta (`Alerta 15 dias enviado`, `Alerta 7 dias enviado`, `Alerta 1 dia enviado`) e apoiar o acompanhamento operacional.

## Matriz de Rastreabilidade de Requisitos (RTT)

| ID | Requisito | Origem | Caso de Teste | Status | CR |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **REQ-01** | Cálculo de vagas, prazos/vigência e bloqueio de *overbooking* (`US-01`) | Discovery / Diretor e Operação | `TC-02`, `TC-03` | Especificado | — |
| **REQ-02** | Base única de clientes e prevenção de duplicidade (`US-02`) | Discovery / Atendentes | `TC-01` | Especificado | — |
| **REQ-03** | Reserva com *Master-Detail*, consolidação financeira/quitação e campos operacionais (`US-03`) | Discovery / Operação | `TC-02`, `TC-05` | Especificado | — |
| **REQ-04** | Fluxos agendados de 15, 7 e 1 dia (`US-04`) | Discovery / Relacionamento | `TC-04` | Especificado | — |

## Dicionário de Dados (Conforme Schema da Org)

### 1. Clientes (`Account`)
- **Campos principais:** `Nome da conta` (obrigatório), `CPF` (obrigatório / chave de unicidade), `Data de Nascimento`, `Idade` (calculado após salvar), `Cliente VIP`, `Número da conta`, `Proprietário da conta`, `Telefone`, `e-mail`, `Contato Principal`, `Conta pai`, campos de endereço de cobrança e `Descrição`.
- **Relacionamento:** Pai (*Master*) em `Reserva__c` via `Cliente__c` (*Master-Detail(Account)*).

### 2. Destinos (`Destino__c`)
- **Campos principais:** Identificação do destino e atributos geográficos (ex.: destino, país, continente).
- **Relacionamento:** Referenciado por `Pacote_de_Viagem__c`. **Não possui relacionamento direto com `Atividade_Turistica__c`.**

### 3. Pacotes de Viagens (`Pacote_de_Viagem__c`)
- **Record Types:** *Pacote Sazonal* e *Pacote Perene*.
- **Campos principais:** `Nome de Pacote de Viagem`, `Preço Base`, `Nível de Luxo` (*Standard*, *Plus*, *Advanced*), `Destino`, `País`, `Continente`, `Ativo`, `Necessário Passaporte`, `Imagem do Pacote`, `Proprietário`, `Data de Início`, `Data final`, `Duração`, `Limite de Pessoas`, `Total de Pessoas Reservadas` (*Roll-up Summary*), `Vagas Disponíveis` (*Fórmula*) e `Preço Total`.
- **Relacionamentos:** Pai (*Master*) em `Reserva__c` via `Pacote_de_Viagem__c` (*Master-Detail(Pacote de Viagem)*) e referenciado em `Atividade_Turistica__c` via `Pacote_de_Viagem__c` (*Lookup*).

### 4. Reservas (`Reserva__c`)
- **Relacionamentos:** `Cliente__c` (*Master-Detail(Account)*), `Pacote_de_Viagem__c` (*Master-Detail(Pacote de Viagem)*), `Atividade_Turistica__c` (*Lookup(Atividade Turística)*).
- **Campos principais:** `Número da Reserva`, `Reserva`, `Alerta 15 dias enviado`, `Alerta 7 dias enviado`, `Alerta 1 dia enviado`, `Data e Hora Reserva`, `Status da Reserva`, `Destino`, `Necessário Passaporte`, `Data Início`, `Data Término`, `Quantidade de pessoas` (`Number(2, 0)`), `Serviços Adicionais` (`Picklist (Multi-Select)`), `Valor da Reserva`, `Desconto`, `Valor Total da Reserva`, `Forma de Pagamento` (`Picklist`), `Valor Pago`, `Pagamento Concluído` (`Checkbox`) e lista relacionada *Itens das Reservas*.

### 5. Atividades Turísticas (`Atividade_Turistica__c`)
- **Campos principais:** `Name` (`Text(80)`), `Nome_da_Atividade__c` (`Text Area(255)`), `Duracao_Estimada__c` (`Number(18, 0)`), `Pacote_de_Viagem__c` (`Lookup(Pacote de Viagem)`), `Pais_de_Destino__c` (`Formula (Text)`) e `Custo_Adicional__c` (`Currency(16, 2)`).

## Wireframes / Mapeamento Funcional de Telas
*(Estrutura de campos, seções e ações por tela para alinhamento funcional e validação da solução na Org)*

- **Jornada Guiada de Atendimento (Screen Flow):** Fluxo guiado em tela contendo busca/cadastro rápido de cliente (`Account`), seleção de `Destino__c` e `Pacote_de_Viagem__c`, definição da `Quantidade de pessoas` e adição de `Atividade_Turistica__c`, com botões de navegação (*Avançar*, *Voltar* e *Concluir*).
- **Criar Cliente (`Account`):** Modal padronizado com seções *Informações sobre a conta* (com destaque para `CPF` obrigatório e dados pessoais), *Informações de endereço*, *Informações do sistema* e *Informações de descrição*, com botões *Cancelar*, *Salvar e criar* e *Salvar*.
- **Destinos (`Destino__c`):** Registro contendo seções *Informações do Destino* (`Nome do Destino`, `País`, `Continente`), lista relacionada de `Pacotes de Viagem` associados e *Informações do sistema*.
- **Pacote de Viagem (`Pacote_de_Viagem__c`):** Layout segregado por *Record Type* (*Pacote Sazonal* vs. *Pacote Perene*), com abas *Relacionado* e *Detalhes*, seção *Informações* (com dados técnicos à esquerda, `Imagem do Pacote` e campos de capacidade/precificação: `Limite de Pessoas`, `Total de Pessoas Reservadas`, `Vagas Disponíveis`, `Preço Base` e `Preço Total`), lista relacionada de `Atividades Turísticas` e *Informações do sistema*.
- **Reserva (`Reserva__c`):** Registro detalhado com ações *Nova Reserva*, *Editar* e *Excluir*, seções *Informações* (com alertas de 15, 7 e 1 dia), *Informações da Reserva*, *Informações Financeiras* (`Valor da Reserva`, `Desconto`, `Valor Total da Reserva`, `Valor Pago` e `Pagamento Concluído`), lista relacionada *Itens das Reservas* (`Atividade_Turistica__c`) e *Informações do sistema*.
- **Atividades Turísticas (`Atividade_Turistica__c`):** Layout de suporte contendo seções *Informações da Atividade* (`Nome da Atividade`, `Pacote de Viagem` vinculado via Lookup, `Duração Estimada`, `País de Destino` e `Custo Adicional`) e *Informações do sistema*.

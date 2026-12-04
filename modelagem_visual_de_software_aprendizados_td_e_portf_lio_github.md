# Modelagem Visual de Software — Aprendizados, TD e Portfólio GitHub

## O Que Aprendi Nessa Matéria

Ao longo da disciplina de **Modelagem Visual de Software**, aprendi que modelar não é apenas "desenhar diagramas" nem acumular artefatos decorativos: é **construir entendimento compartilhado**, transformar problemas reais em decisões verificáveis e garantir que todos os modelos contem a mesma história ao longo do ciclo de vida do software.

Os principais aprendizados que consolidaram a minha visão de engenharia foram:
* **O problema raramente nasce no código:** falhas de alinhamento, ambiguidade de requisitos e perda de contexto costumam surgir muito antes da implementação; a Engenharia de Software trata da gestão de conhecimento e da redução de incertezas, não apenas da escrita de código.
* **Cada nível de abstração resolve um ponto cego do anterior:** requisitos e casos de uso (de negócio e de sistema) alinham necessidade e escopo; diagramas de classes organizam responsabilidades estruturais; diagramas de sequência validam a colaboração dinâmica e o acoplamento em tempo de execução; diagramas de estados controlam a coerência temporal e os limites válidos do ciclo de vida; diagramas de atividades estruturam a lógica operacional, decisões explícitas e paralelismo; e o **BPMN** amplia o olhar para a operação organizacional (onde pessoas, áreas, parceiros e sistemas participam, e o software é apenas um participante — evitando a "digitalização da confusão").
* **Rastreabilidade, auditoria e governança na era da IA:** o código explica *como* algo é feito, mas não preserva o *porquê* da decisão. Com a Inteligência Artificial acelerando a geração de artefatos, o gargalo desloca-se para a validação e o risco de *inconsistência acelerada*; a rastreabilidade (progressiva, regressiva e bidirecional), a matriz de rastreabilidade e a auditoria de evidências cruzadas passam a ser essenciais para detetar órfãos, mapear impactos de mudança e manter o conhecimento vivo.

---

## Ideia de Projeto — *TraceLedger Studio* (Plataforma de Governança e Rastreabilidade de Mudanças para Pequenas Operações de TI)

### Proposta de Valor
Criar uma aplicação web leve (com repositório Git-friendly em Markdown/JSON e visualização interativa) voltada a pequenas *software houses*, consultorias e squads independentes que precisam manter **rastreabilidade bidirecional** entre regras de negócio, requisitos, modelos visuais (Classes, Sequência, Estados, Atividades e BPMN), *commits* e critérios de aceite — sem burocracia de planilhas manuais.

### Escopo Essencial (MVP)
1. **Grafo/Matriz de Rastreabilidade Viva:** vincula `Requisito` $\leftrightarrow$ `Caso de Uso` $\leftrightarrow$ `Entidade/Operação` $\leftrightarrow$ `Estado/Fluxo` $\leftrightarrow$ `PR/Commit` e aponta automaticamente itens órfãos ou sem cobertura.
2. **Simulador de Análise de Impacto (Change Request):** ao simular a alteração ou remoção de um requisito ou regra de negócio, lista os artefatos dependentes, os estados afetados e o risco de efeito cascata antes da mudança ser aprovada.
3. **Painel de Auditoria de Coerência:** executa checagens objetivas (ex.: requisito sem critério/vinculação, alteração sem justificativa de negócio ou inconsistência entre regra e fluxo) gerando um relatório de evidências para revisão humana.

---

## Estudo de Caso — Auditoria e Modelagem Integrada da *NexusDev Studio*

O estudo de caso a seguir materializa o **Trabalho de Disciplina (TD)** completo aplicado à **NexusDev Studio**, uma pequena operação de desenvolvimento de software sob medida e consultoria técnica.

---

# TRABALHO DE DISCIPLINA (TD)
## Auditoria e Modelagem Integrada de uma Operação Profissional de TI
**Disciplina:** Modelagem Visual de Software  
**Cenário Escolhido:** *NexusDev Studio* — Pequena *Software House* e Consultoria de Desenvolvimento Sob Demanda

---

## ETAPA 1 — COMPREENSÃO DO NEGÓCIO

### 1.1 Contextualização
A **NexusDev Studio** é uma pequena operação profissional de Tecnologia da Informação (boutique de desenvolvimento de software sob medida e consultoria técnica) composta por 1 Gestor/Arquiteto Principal, 2 Desenvolvedores Full-Stack, 1 Analista de QA/Suporte e prestadores especialistas externos sob demanda (UX/UI e Cloud/DevOps). A operação atende pequenas e médias empresas na conceção, construção e evolução de sistemas web e APIs de integração.

### 1.2 Problema Central
Embora a operação entregue projetos funcionalmente ativos, o ciclo comercial e operacional (da prospeção e orçamento até à homologação e encerramento) não é formalmente modelado. As decisões ficam concentradas na memória do gestor, as regras de aprovação de escopo e faturamento variam por cliente, alterações de requisitos ocorrem informalmente por mensagens sem impacto avaliado e não há rastreabilidade entre o que foi contratado, modelado, codificado e testado. Isso gera retrabalho, atrasos nas entregas, erosão de margem financeira e insegurança em auditorias técnicas.

### 1.3 Objetivos da Operação
* Padronizar o fluxo ponta a ponta de atendimento, orçamentação, execução, homologação e faturamento de projetos.
* Garantir que nenhuma funcionalidade seja desenvolvida sem requisito aprovado e orçamento vinculado (eliminação de *scope creep* informal).
* Assegurar rastreabilidade bidirecional completa entre necessidade do cliente, regras de negócio, modelos visuais, código e testes.
* Reduzir o tempo de ciclo entre a aprovação da proposta e o início da execução técnica, automatizando validações de estado e notificações operacionais.

### 1.4 Principais Stakeholders
* **Cliente (Contratante):** solicita soluções ou evoluções, valida requisitos, aprova propostas comerciais, homologa entregas e realiza pagamentos.
* **Gestor / Arquiteto de Solução:** conduz o diagnóstico inicial, estima esforço, aprova viabilidade técnica, governa mudanças de escopo e audita a coerência dos artefatos.
* **Engenheiro de Software (Desenvolvedor):** elabora/refina modelos técnicos, implementa funcionalidades rastreadas e corrige não conformidades.
* **Analista de QA:** executa planos de teste vinculados aos requisitos e emite parecer de liberação para homologação.
* **Parceiro / Fornecedor Especializado (UX/UI ou Infraestrutura Cloud):** fornece protótipos ou provisiona ambientes sob demanda mediante solicitação formal da operação.
* **Analista Financeiro (Administrativo):** emite cobranças de entrada/marcos de entrega, valida compensação bancária e libera faturamento final.

### 1.5 Regras de Negócio (RN)
* **RN01 — Bloqueio de Execução sem Contrato e Entrada:** Nenhum projeto pode iniciar desenvolvimento sem proposta formalmente aprovada pelo Cliente e confirmação financeira da parcela inicial (mínimo de 40% do valor total).
* **RN02 — Origem Verificável de Escopo:** Toda demanda técnica alocada em sprint deve estar vinculada a pelo menos um Requisito Funcional aprovado; demandas sem origem rastreável são classificadas como *Solicitação de Mudança (Change Request)*.
* **RN03 — Avaliação Obrigatória de Impacto:** Qualquer alteração solicitada após a aprovação da linha de base exige análise formal de impacto em prazo, custo e artefatos antes de ser aceita ou rejeitada.
* **RN04 — Alocação Condicionada de Parceiros:** A contratação de fornecedor externo (UX/UI ou Cloud) só pode ser disparada após a aprovação comercial do projeto e dentro do teto orçamentário previsto na estimativa.
* **RN05 — Portão de Qualidade Pré-Homologação:** Uma entrega somente transita para o estado *Em Homologação pelo Cliente* após aprovação integral nos critérios de aceitação executados pelo QA.
* **RN06 — Aceite Tácito por Prazo:** Após a disponibilização em ambiente de homologação, o Cliente dispõe de 5 dias úteis para aceite ou reporte formal de desvios; na ausência de manifestação, o marco é considerado homologado conforme cláusula contratual.
* **RN07 — Encerramento Condicionado à Quitação:** O código-fonte final, credenciais de produção e documentação consolidada só são transferidos definitivamente após a liquidação financeira da parcela final.

---

## ETAPA 2 — ENGENHARIA DE REQUISITOS

### 2.1 Requisitos Funcionais (RF)
* **RF01 — Registrar Solicitação de Projeto:** O sistema deve permitir que o Cliente ou Gestor registe uma nova demanda contendo objetivo de negócio, contexto, prazo desejado e anexos iniciais.
* **RF02 — Estruturar e Versionar Requisitos:** O sistema deve permitir cadastrar, classificar e versionar Requisitos Funcionais, Não Funcionais e Regras de Negócio vinculados a um projeto.
* **RF03 — Elaborar Estimativa e Proposta Comercial:** O sistema deve calcular o esforço estimado com base nos requisitos levantados, incluir custos de parceiros externos e gerar proposta comercial formal.
* **RF04 — Registar Aprovação ou Rejeição de Proposta:** O sistema deve permitir ao Cliente aprovar eletronicamente a proposta comercial ou solicitar revisão, registando data, hora e versão aprovada.
* **RF05 — Validar Pagamento de Entrada e Marcos:** O sistema deve permitir ao Financeiro confirmar o pagamento da entrada ou parcela de marco, desbloqueando automaticamente a transição de estado do projeto.
* **RF06 — Gerir Ordem de Serviço de Parceiro Externo:** O sistema deve emitir ordens de serviço para fornecedores especializados (UX/UI ou Cloud) vinculadas a requisitos específicos e controlar o recebimento dos entregáveis.
* **RF07 — Vincular Artefatos de Modelagem e Implementação:** O sistema deve permitir associar cada requisito aos respetivos Casos de Uso, Classes, Métodos, Diagramas e *commits*/PRs de código.
* **RF08 — Submeter e Avaliar Solicitação de Mudança (CR):** O sistema deve registar pedidos de alteração de escopo pós-aprovação, exigindo preenchimento da matriz de impacto (prazo, custo e artefatos afetados) antes da decisão.
* **RF09 — Registar Execução de Testes e Parecer de QA:** O sistema deve permitir ao Analista de QA vincular casos de teste a cada requisito e emitir parecer de *Aprovado* ou *Reprovado com Não Conformidades*.
* **RF10 — Conduzir Homologação e Aceite de Entrega:** O sistema deve notificar o Cliente quando uma entrega estiver pronta, permitir registar o aceite formal ou apontamentos e contabilizar o prazo de aceite tácito.
* **RF11 — Gerar Matriz de Rastreabilidade e Relatório de Auditoria:** O sistema deve gerar automaticamente a matriz de rastreabilidade bidirecional e sinalizar requisitos órfãos, funcionalidades sem origem ou artefatos inconsistentes.

### 2.2 Requisitos Não Funcionais (RNF)
* **RNF01 — Auditabilidade e Trilha Imutável:** Todas as mudanças de estado, aprovações de proposta, pareceres de QA e alterações de requisitos devem gerar registo de auditoria imutável com autor, *timestamp* e valores anterior/novo.
* **RNF02 — Desempenho de Consulta e Geração de Matriz:** A geração da Matriz de Rastreabilidade e a verificação de consistência de um projeto com até 200 requisitos devem ocorrer em menos de 3 segundos.
* **RNF03 — Segurança e Controle de Acesso Baseado em Papéis (RBAC):** O acesso às funcionalidades e transições de estado deve respeitar perfis estritos (Cliente, Gestor, Desenvolvedor, QA, Parceiro e Financeiro) com autenticação multifator.
* **RNF04 — Disponibilidade Operacional:** A plataforma de gestão e rastreabilidade deve manter disponibilidade mínima de 99,5% em horário comercial.
* **RNF05 — Interoperabilidade via API REST:** O sistema deve expor endpoints RESTful autenticados (JSON/OpenAPI) para integração com repositórios Git (vínculo de *commits*) e *gateway* de pagamentos/faturamento.

### 2.3 Premissas e Restrições
* **Premissas:** (P1) Todos os colaboradores internos e parceiros utilizarão a plataforma como fonte única oficial de requisitos e artefatos; (P2) Os clientes possuem acesso web para aprovação de propostas e homologação.
* **Restrições:** (R1) Conformidade obrigatória com a LGPD para dados cadastrais e contratuais; (R2) Proibição arquitetural de avanço de estado no banco de dados sem validação da máquina de estados na camada de domínio; (R3) Orçamento limitado a infraestrutura cloud gerenciada de baixo custo operacional.

---

## ETAPA 3 — MODELAGEM DE NEGÓCIO (CASOS DE USO DE NEGÓCIO — CUN)

| ID | Caso de Uso de Negócio (CUN) | Ator Primário | Atores Secundários / Envolvidos | Objetivo de Negócio | Entrega de Valor |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CUN01** | **Contratar Solução de Software Sob Medida** | Cliente | Gestor, Financeiro | Transformar uma necessidade empresarial do cliente em um acordo técnico e comercial formalizado. | Escopo delimitado, orçamento aprovado e compromisso financeiro estabelecido. |
| **CUN02** | **Executar Projeto com Governança Técnica** | Gestor | Desenvolvedor, Parceiro Externo, QA | Construir, integrar e validar a solução contratada mantendo aderência às regras de negócio. | Entregável técnico validado internamente e aderente aos requisitos contratados. |
| **CUN03** | **Gerir Mudanças de Escopo Contratual** | Cliente | Gestor, Financeiro | Avaliar, negociar e formalizar alterações de requisitos durante o andamento do projeto. | Decisão transparente sobre impacto de custo/prazo, evitando retrabalho não remunerado. |
| **CUN04** | **Homologar e Encerrar Entrega de Valor** | Cliente | QA, Gestor, Financeiro | Validar o produto em ambiente de aceite, liquidar obrigações financeiras e transferir ativos. | Solução em operação no cliente com propriedade intelectual e documentação entregues. |

---

## ETAPA 4 — MODELAGEM DE SISTEMA (CASOS DE USO DE SISTEMA — CUS)

| ID | Caso de Uso de Sistema (CUS) | Ator(es) de Sistema | CUN Relacionado | Requisitos Associados | Comportamento Observável do Sistema |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CUS01** | **Registar Solicitação e Requisitos** | Cliente, Gestor | CUN01 | RF01, RF02 | Regista a demanda inicial, estrutura requisitos versionados e associa regras de negócio. |
| **CUS02** | **Gerar e Submeter Proposta Comercial** | Gestor | CUN01 | RF03 | Consolida estimativas de esforço e custos de parceiros, gerando proposta para revisão do cliente. |
| **CUS03** | **Aprovar Proposta Comercial** | Cliente | CUN01 | RF04, RNF01 | Regista o aceite formal do cliente, congela a linha de base v1.0 e notifica o financeiro. |
| **CUS04** | **Confirmar Compensação Financeira** | Financeiro (ou Gateway API) | CUN01, CUN04 | RF05, RNF05 | Valida o pagamento de entrada/marco e transita o estado do projeto para execução ou encerramento. |
| **CUS05** | **Alocar e Receber Entrega de Parceiro** | Gestor, Parceiro Externo | CUN02 | RF06 | Emite ordem de serviço vinculada ao requisito e regista a entrega técnica do fornecedor. |
| **CUS06** | **Rastrear Artefatos de Engenharia** | Desenvolvedor, Gestor | CUN02 | RF07, RNF05 | Associa requisitos a diagramas, classes, métodos e *commits* do repositório Git. |
| **CUS07** | **Processar Solicitação de Mudança (CR)** | Cliente, Gestor | CUN03 | RF08, RNF01 | Regista pedido de mudança, exige parecer técnico de impacto e atualiza linha de base se aprovado. |
| **CUS08** | **Executar Validação de Qualidade (QA)** | Analista de QA | CUN02 | RF09, RNF01 | Regista execução de testes por requisito e libera ou bloqueia o avanço para homologação. |
| **CUS09** | **Registar Homologação e Aceite** | Cliente, Temporizador Sistema | CUN04 | RF10, RNF01 | Regista aceite formal, apontamentos de ajuste ou aplica aceite tácito após 5 dias úteis. |
| **CUS10** | **Auditar Rastreabilidade do Projeto** | Gestor | CUN02, CUN04 | RF11, RNF02 | Cruza todos os artefatos do projeto, gera a matriz e aponta elos rompidos ou órfãos. |

---

## ETAPA 5 — MODELAGEM ESTRUTURAL (DIAGRAMA DE CLASSES)

```mermaid
classDiagram
    direction TB

    class Cliente {
        -UUID id
        -String razaoSocial
        -String cnpj
        -String emailContato
        +solicitarProjeto(dados) Projeto
        +aprovarProposta(propostaId) void
        +homologarEntrega(entregaId, aprovado, obs) void
    }

    class Projeto {
        -UUID id
        -String codigo
        -String titulo
        -EstadoProjeto estadoAtual
        -Date dataCriacao
        -Date prazoPrevisto
        +adicionarRequisito(req) void
        +iniciarExecucao() void
        +submeterHomologacao() void
        +encerrarProjeto() void
        +validarTransicao(novoEstado) Boolean
    }

    class Requisito {
        -UUID id
        -String codigo
        -String descricao
        -TipoRequisito tipo
        -Int versao
        -Boolean aprovado
        +atualizarVersao(novaDesc) void
        +vincularArtefato(artefato) void
        +verificarCobertura() Boolean
    }

    class PropostaComercial {
        -UUID id
        -Int numeroVersao
        -Decimal valorTotal
        -Decimal percentualEntrada
        -Boolean aprovada
        -DateTime dataAprovacao
        +calcularTotal(horas, valorHora, custoParceiros) Decimal
        +congelarLinhaBase() void
    }

    class Pagamento {
        -UUID id
        -TipoParcela tipo
        -Decimal valor
        -Boolean confirmado
        -DateTime dataConfirmacao
        +confirmarLiquidacao() void
    }

    class OrdemServicoParceiro {
        -UUID id
        -String especialidade
        -Decimal valorAcordado
        -Boolean concluida
        +emitirOrdem(reqId, valor) void
        +registrarEntregavel(urlArtefato) void
    }

    class SolicitacaoMudanca {
        -UUID id
        -String justificativa
        -Int impactoDias
        -Decimal impactoCusto
        -StatusCR status
        +avaliarImpacto(dias, custo, artefatos) void
        +decidir(aprovado) void
    }

    class ArtefatoRastreavel {
        -UUID id
        -TipoArtefato tipo
        -String identificador
        -String referenciaRepositorio
        +validarIntegridade() Boolean
    }

    class ParecerQA {
        -UUID id
        -Boolean aprovado
        -String relatorioEvidencias
        -DateTime dataExecucao
        +emitirParecer(reqId, status, evidencias) void
    }

    Cliente "1" --> "1..*" Projeto : contrata >
    Projeto "1" *-- "1..*" Requisito : compõe >
    Projeto "1" *-- "1..*" PropostaComercial : possui >
    PropostaComercial "1" *-- "1..*" Pagamento : gera >
    Projeto "1" o-- "0..*" OrdemServicoParceiro : delega >
    Projeto "1" o-- "0..*" SolicitacaoMudanca : recebe >
    Requisito "1" -- "0..*" SolicitacaoMudanca : sofre impacto <
    Requisito "1" *-- "0..*" ArtefatoRastreavel : rastreia >
    Requisito "1" *-- "0..*" ParecerQA : validado por >
```

---

## ETAPA 6 — MODELAGEM COMPORTAMENTAL

### 6.1 Diagrama de Sequência — Cenário Principal: Aprovação de Proposta e Desbloqueio para Execução (CUS03 + CUS04)

```mermaid
sequenceDiagram
    autonumber
    actor C as Cliente
    actor F as Financeiro
    participant P as Projeto
    participant Prop as PropostaComercial
    participant Pag as Pagamento
    participant Aud as TrilhaAuditoria

    C->>Prop: aprovarProposta(propostaId)
    activate Prop
    Prop->>Prop: congelarLinhaBase()
    Prop->>Aud: registrarEvento("PROPOSTA_APROVADA", propostaId)
    Prop-->>C: confirmaçãoAprovação
    deactivate Prop

    Note over P,Pag: Projeto permanece em AGUARDANDO_ENTRADA (RN01)

    F->>Pag: confirmarLiquidacao(pagamentoId)
    activate Pag
    Pag->>Pag: confirmado = true
    Pag->>Prop: notificarEntradaQuitada()
    activate Prop
    Prop->>P: iniciarExecucao()
    activate P
    P->>P: validarTransicao(EM_EXECUCAO)
    alt Proposta Aprovada == true E Entrada Quitada == true
        P->>P: estadoAtual = EM_EXECUCAO
        P->>Aud: registrarEvento("PROJETO_INICIADO", projetoId)
        P-->>Prop: statusAtualizado(EM_EXECUCAO)
    else Condição Inválida
        P-->>Prop: erroRegraNegocio("Bloqueio RN01")
    end
    deactivate P
    deactivate Prop
    Pag-->>F: reciboLiquidacaoConfirmada
    deactivate Pag
```

### 6.2 Diagrama de Estados — Entidade `Projeto` (Controle de Coerência Temporal)

```mermaid
stateDiagram-v2
    [*] --> EmDiagnostico : RF01 / Solicitação registada

    EmDiagnostico --> EmOrcamentacao : Requisitos mínimos estruturados
    EmOrcamentacao --> AguardandoAprovacao : Proposta submetida ao Cliente
    AguardandoAprovacao --> EmOrcamentacao : Revisão solicitada pelo Cliente
    AguardandoAprovacao --> Cancelado : Proposta recusada definitivamente

    AguardandoAprovacao --> AguardandoEntrada : Proposta aprovada (Linha de base congelada)
    AguardandoEntrada --> EmExecucao : Entrada >= 40% confirmada [RN01]
    AguardandoEntrada --> Cancelado : Prazo de pagamento expirado

    EmExecucao --> EmAnaliseMudanca : CR submetida [RN03]
    EmAnaliseMudanca --> EmExecucao : CR aprovada ou rejeitada (Baseline atualizada)

    EmExecucao --> EmValidacaoQA : Desenvolvimento concluído
    EmValidacaoQA --> EmExecucao : QA reprovado (Não conformidades) [RN05]
    EmValidacaoQA --> EmHomologacao : QA aprovado integralmente [RN05]

    EmHomologacao --> EmExecucao : Ajustes solicitados pelo Cliente
    EmHomologacao --> AguardandoQuitacao : Aceite formal ou tácito (5 dias úteis) [RN06]

    AguardandoQuitacao --> Encerrado : Parcela final liquidada [RN07]
    Encerrado --> [*]
    Cancelado --> [*]
```

### 6.3 Diagrama de Atividades — Fluxo Operacional de Execução, Mudança e Entrega

```mermaid
flowchart TD
    Start((Início)) --> A1[Receber Projeto em Execução]
    A1 --> D1{Requer Parceiro<br/>Externo? RN04}

    D1 -- Sim --> Fork1[ ]
    D1 -- Não --> A4[Implementar Funcionalidades Rastreadas]

    Fork1 --> A2[Emitir OS Parceiro UX/Cloud]
    Fork1 --> A3[Estruturar Arquitetura e Núcleo]
    A2 --> Join1[ ]
    A3 --> Join1
    Join1 --> A4

    A4 --> D2{Surgiu Pedido de<br/>Mudança? RN02}
    D2 -- Sim --> A5[Analisar Impacto Prazo/Custo RN03]
    A5 --> D3{Cliente Aprova<br/>Aditivo?}
    D3 -- Sim --> A6[Atualizar Baseline e Matriz]
    D3 -- Não --> A7[Manter Escopo Original]
    A6 --> A4
    A7 --> A4

    D2 -- Não --> A8[Submeter para Testes de QA]
    A8 --> D4{QA Aprovou<br/>100% Critérios? RN05}
    D4 -- Não --> A9[Registar Não Conformidades]
    A9 --> A4

    D4 -- Sim --> A10[Disponibilizar em Homologação]
    A10 --> D5{Aceite Formal ou<br/>5 Dias Úteis? RN06}
    D5 -- Ajustes --> A4
    D5 -- Aceito --> A11[Confirmar Quitação Final RN07]
    A11 --> A12[Transferir Código e Encerrar]
    A12 --> End((Fim))
```

---

## ETAPA 7 — MODELAGEM ORGANIZACIONAL (BPMN 2.0)

```mermaid
flowchart LR
    subgraph Pool_Cliente [Pool: Cliente Contratante]
        direction LR
        C_Start((Solicitar<br/>Demanda)) --> C_Avaliar[Avaliar Proposta<br/>Comercial]
        C_Avaliar --> C_DecProp{Aprova?}
        C_DecProp -- Não --> C_FimCanc((Fim:<br/>Cancelado))
        C_DecProp -- Sim --> C_PagarEnt[Pagar Parcela<br/>de Entrada]
        C_Homologar[Homologar Entrega<br/>em Staging] --> C_DecHom{Aceita?}
        C_DecHom -- Ajustes --> C_MsgAjuste[/Enviar Apontamentos/]
        C_DecHom -- Sim --> C_PagarFim[Quitar Parcela<br/>Final]
        C_Receber[Receber Código<br/>e Documentação] --> C_FimOk((Fim:<br/>Concluído))
    end

    subgraph Pool_Nexus [Pool: NexusDev Studio]
        direction LR
        subgraph Lane_Gestao [Lane: Gestão & Arquitetura]
            G_Diag[Diagnosticar e<br/>Levantar Requisitos] --> G_Prop[Elaborar Estimativa<br/>e Proposta]
            G_OS[Acionar Parceiro<br/>UX/Cloud]
            G_Aud[Auditar Matriz e<br/>Liberar Ativos]
        end

        subgraph Lane_Eng [Lane: Engenharia & QA]
            E_Dev[Desenvolver e Vincular<br/>Artefatos no Sistema] --> E_QA[Executar Testes<br/>de Aceitação]
            E_DecQA{QA OK?}
            E_DecQA -- Não --> E_Dev
            E_DecQA -- Sim --> E_Deploy[Publicar em<br/>Homologação]
        end

        subgraph Lane_Fin [Lane: Financeiro]
            F_ConfEnt[Validar Entrada<br/>40% RN01]
            F_ConfFim[Validar Quitação<br/>Final RN07]
        end
    end

    subgraph Pool_Parceiro [Pool: Parceiro Especializado UX/Cloud]
        P_Exec[Executar Demanda<br/>Especializada] --> P_Ent[Entregar Protótipo /<br/>Ambiente]
    end

    C_Start -.-> G_Diag
    G_Prop -.-> C_Avaliar
    C_PagarEnt -.-> F_ConfEnt
    F_ConfEnt --> G_OS
    G_OS -.-> P_Exec
    P_Ent -.-> E_Dev
    F_ConfEnt --> E_Dev
    E_Deploy -.-> C_Homologar
    C_MsgAjuste -.-> E_Dev
    C_PagarFim -.-> F_ConfFim
    F_ConfFim --> G_Aud
    G_Aud -.-> C_Receber
```

---

## ETAPA 8 — AUDITORIA DA MODELAGEM

1. **Existe algum requisito sem representação? (Requisito Órfão):** Todos os 11 Requisitos Funcionais (`RF01` a `RF11`) estão mapeados em Casos de Uso de Sistema, operações de domínio e atividades. Os Requisitos Não Funcionais (`RNF01` a `RNF05`) não constam como classes de domínio no diagrama principal, exigindo vínculo explícito a componentes transversais (`TrilhaAuditoria`, RBAC e API REST) para não perderem rastreabilidade na implementação.
2. **Existe alguma funcionalidade sem justificativa? (Funcionalidade Órfã):** Cada operação das classes (`solicitarProjeto()`, `congelarLinhaBase()`, `validarTransicao()`, `avaliarImpacto()`, `emitirParecer()`) deriva de requisitos e regras de negócio explícitas (`RN01`–`RN07`).
3. **Existe alguma classe sem responsabilidade clara?** Nenhuma classe atua como *Objeto Deus* ou concentrador genérico; cada entidade possui responsabilidade delimitada e coerente com seu papel no ciclo de vida.
4. **Existe algum processo sem suporte do sistema?** A negociação comercial inicial e o diálogo exploratório de diagnóstico permanecem fora da automação rígida por escolha deliberada de governança consultiva.
5. **Existem inconsistências entre os modelos?** A relação de pagamento foi alinhada da ligação direta com `Projeto` para a dependência de `PropostaComercial` (`PropostaComercial "1" *-- "1..*" Pagamento`), eliminando divergência entre modelo estrutural, sequência e regras contratuais.

---

## ETAPA 9 — MATRIZ DE RASTREABILIDADE BIDIRECIONAL

| Req | CUN | CUS | Classe | Método Principal | Estado Vinculado | Atividade | BPMN (Lane) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **RF01** | CUN01 | CUS01 | `Cliente` / `Projeto` | `solicitarProjeto()` | `EmDiagnostico` | Receber Demanda Inicial | Gestão & Arquitetura |
| **RF02** | CUN01 | CUS01 | `Projeto` / `Requisito` | `adicionarRequisito()` | `EmOrcamentacao` | Estruturar Requisitos | Gestão & Arquitetura |
| **RF03** | CUN01 | CUS02 | `PropostaComercial` | `calcularTotal()` | `AguardandoAprovacao` | Elaborar Estimativa/Proposta | Gestão & Arquitetura |
| **RF04** | CUN01 | CUS03 | `PropostaComercial` | `congelarLinhaBase()` | `AguardandoEntrada` | Avaliar Proposta Comercial | Pool Cliente |
| **RF05** | CUN01 | CUS04 | `Pagamento` / `Projeto` | `confirmarLiquidacao()` | `EmExecucao` | Validar Entrada 40% | Financeiro |
| **RF06** | CUN02 | CUS05 | `OrdemServicoParceiro` | `emitirOrdem()` | `EmExecucao` | Emitir OS Parceiro UX/Cloud | Gestão / Pool Parceiro |
| **RF07** | CUN02 | CUS06 | `ArtefatoRastreavel` | `vincularArtefato()` | `EmExecucao` | Implementar Funcionalidades | Engenharia & QA |
| **RF08** | CUN03 | CUS07 | `SolicitacaoMudanca` | `avaliarImpacto()` | `EmAnaliseMudanca` | Analisar Impacto Prazo/Custo | Gestão & Arquitetura |
| **RF09** | CUN02 | CUS08 | `ParecerQA` | `emitirParecer()` | `EmValidacaoQA` | Executar Testes de Aceitação | Engenharia & QA |
| **RF10** | CUN04 | CUS09 | `Cliente` / `Projeto` | `homologarEntrega()` | `EmHomologacao` | Homologar Entrega em Staging | Pool Cliente |
| **RF11** | CUN02 | CUS10 | `Requisito` / `ArtefatoRastreavel` | `verificarCobertura()` | `AguardandoQuitacao` | Auditar Matriz e Liberar Ativos | Gestão & Arquitetura |

---

## ETAPA 10 — ANÁLISE DE IMPACTO E RISCOS

* **Requisitos de Maior Impacto:** `RF02` (Versionamento de Requisitos), `RF05` (Validação Financeira) e `RF08` (Gestão de Solicitações de Mudança).
* **Elementos de Maior Responsabilidade:** `Projeto` (controle de transições e ciclo de vida) e `Requisito` (ponto central de rastreabilidade entre escopo, execução, testes e mudanças).
* **Alterações com Maior Efeito Cascata:** Mudança nas regras de pagamento/quitação (`RN01` e `RN07`) ou no prazo de aceite tácito (`RN06`), afetando classes, sequência, máquina de estados, BPMN e fluxos financeiros.
* **Riscos e Mitigações:** Mudanças informais sem `Change Request` (`RN02`) mitigadas por vinculação obrigatória a requisito no fluxo de entrega; gargalos de estimativa/auditoria mitigados por checagens automatizadas de cobertura (`RF11`).

---

## ETAPA 11 — REFLEXÃO SOBRE IA E ENGENHARIA DE SOFTWARE

* **Geração Parcial por IA:** rascunhos de requisitos/histórias, estruturas iniciais de classes e testes, scripts de verificação de cobertura e apoio na redação de documentação.
* **Validação Humana Obrigatória:** regras de negócio contratuais/financeiras (`RN01`–`RN07`), transições críticas da máquina de estados, análise de impacto de mudanças e auditoria final de coerência.
* **Rastreabilidade como Guardrail:** impede a propagação silenciosa de *inconsistência acelerada*, garantindo que cada artefato gerado (humano ou por IA) possua origem verificável e coerência com os demais níveis de abstração.

---

## CONSIDERAÇÕES FINAIS

Modelar e auditar a operação da **NexusDev Studio** reforçou que a qualidade de um sistema depende antes de tudo da clareza do entendimento compartilhado e da preservação do conhecimento ao longo do tempo. Quando cada artefato se conecta a uma decisão justificável e verificável, a evolução do software deixa de ser um salto no escuro e passa a ser um processo de engenharia auditável, resiliente a mudanças de equipe e preparado para trabalhar com IA com segurança.

---

## Linha de Competência — Modelagem Visual, Rastreabilidade e Governança

* **Do Problema à Operação Organizacional:** transição estruturada entre requisitos, casos de uso de negócio e sistema, estrutura de classes, colaboração dinâmica (sequência), controle temporal (estados), fluxo operacional (atividades) e processos organizacionais (BPMN 2.0).
* **Auditoria e Evidências Cruzadas:** identificação sistemática de requisitos ou funcionalidades órfãs, classes sem responsabilidade delimitada, processos desconectados do sistema e divergências entre modelos antes da implementação.
* **Governança de Mudanças e IA Responsável:** uso de matrizes de rastreabilidade bidirecional e análise de impacto para conter efeitos cascata e validar artefatos gerados com apoio de Inteligência Artificial.

---

## Estrutura Sugerida para o Repositório GitHub (`README.md`)

```markdown
# Modelagem Visual de Software — Auditoria, Rastreabilidade e Estudo de Caso (*NexusDev Studio*)

Repositório consolidado da disciplina de **Modelagem Visual de Software**, reunindo aprendizados essenciais, o **Trabalho de Disciplina (TD)** completo, proposta de produto (**TraceLedger Studio**) e arquitetura de rastreabilidade ponta a ponta.

## Sumário
- [Aprendizados da Disciplina](#aprendizados-da-disciplina)
- [Ideia de Projeto: TraceLedger Studio](#ideia-de-projeto-traceledger-studio)
- [Estudo de Caso e TD: NexusDev Studio](#estudo-de-caso-e-td-nexusdev-studio)
- [Linha de Competência](#linha-de-competência)

## Aprendizados da Disciplina
Modelar é construir entendimento compartilhado e preservar o *porquê* das decisões — não apenas desenhar diagramas. Cada modelo resolve uma limitação do anterior (requisito $\rightarrow$ caso de uso $\rightarrow$ classes $\rightarrow$ sequência $\rightarrow$ estados $\rightarrow$ atividades $\rightarrow$ BPMN), culminando na rastreabilidade e na auditoria de coerência na era da IA.

## Ideia de Projeto: TraceLedger Studio
Ferramenta para pequenas operações de TI manterem rastreabilidade bidirecional entre requisitos, modelos, *commits* e testes, simulando impactos de mudança e apontando inconsistências antes do código.

## Estudo de Caso e TD: NexusDev Studio
Modelagem e auditoria completa de uma *software house* e consultoria sob demanda ao longo de 11 etapas: compreensão do negócio e regras (`RN01`–`RN07`), requisitos (`RF01`–`RF11`, `RNF01`–`RNF05`), casos de uso de negócio e sistema, diagramas de classes, sequência, estados e atividades, BPMN 2.0, auditoria de coerência, matriz de rastreabilidade, análise de impacto e reflexão sobre IA.

## Linha de Competência
- **Modelagem Integrada (UML & BPMN 2.0):** alinhamento entre visão de sistema e operação organizacional.
- **Rastreabilidade & Auditoria:** detecção de órfãos, validação por evidências cruzadas e análise de impacto.
- **Governança na Era da IA:** validação humana crítica e contenção de inconsistência acelerada.
```

Este documento registra as atividades, o progresso, os problemas e as soluções da equipe em cada aula de desenvolvimento.

---

## 📅 28/09/2025 - Sprint 0 

**Presentes:** Thiago, Marcelo, Amon, Mateus  

### ✅ Atividades Chave
- **Setup Inicial:** Repositório GitHub criado e estrutura de pastas modular definida (`app`, `hal`, `kernel`, `hardware`, `docs`).  
- **Planejamento:** Organização inicial das Sprints no Trello (migração concluída para o GitHub Projects).  
- **Ambiente de Build:** Início da instalação e do build do LineageOS/AOSP em máquina do laboratório, visando atender à obrigatoriedade.  
- **Revisão de Pré-requisitos:** Foco na finalização dos Laboratórios AOSP pendentes (AOSP1 e AOSP2).  

### ⚠️ Problemas Encontrados
- **Demora de Compilação:** O processo de build inicial do AOSP exige muitas horas, atrasando o setup dos ambientes de desenvolvimento de Kernel e HAL.  
- **Falta de Artefato Base:** Início da pesquisa do AOSP (`ConsumerIrHal`) para obter o formato de dados IR.  

### 🔜 Próximos Passos
- [Amon] Concluir a pesquisa do AOSP (`ConsumerIrHal`) para embasar a decisão do protocolo.  
- [Todos] Continuar o monitoramento do build do LineageOS.  
- [Amon] Finalizar a organização do Kanban no GitHub Projects.  

---

## 📅 01/10/2025 - Sprint 0 

**Presentes:** Thiago, Marcelo, Amon, George, Mateus  

### ✅ Atividades Chave
- **Reunião de Alinhamento e Definição:** Realizada reunião com o Orientador Eduardo Souto para validar o escopo e o cronograma inicial.  
- **Setup do Repositório:** Estrutura de diretórios criada e Kanban board do GitHub Projects organizado com o backlog inicial.  
- **Pesquisa AOSP Concluída:** A análise do código-fonte do AOSP (`ConsumerIr`) foi finalizada, documentando o formato de dados esperado pelo Framework e servindo como entrada para a definição dos protocolos.  
- **Configuração do Ambiente:** Tentativa final de build do LineageOS no notebook do laboratório para o Moto G100.  

### ⚠️ Problemas Encontrados
- **Bloqueio de Protocolo:** A definição do protocolo exato (formato da string no `sysfs`) está pendente da análise final dos dados extraídos da pesquisa do AOSP para otimizar a comunicação serial.  
- **Erro no Setup do LineageOS:** Falha na compilação devido à ausência de arquivos na configuração do LineageOS.  
- **Demora na Compilação:** O tempo de build do AOSP continua sendo um gargalo, impactando o tempo de setup inicial dos desenvolvedores de Kernel e HAL.  

### 🔜 Próximos Passos
- [Amon / Marcelo / Mateus] Agendar reunião imediata para definir e documentar o Contrato **HAL ↔ Kernel** utilizando a pesquisa AOSP como guia.  
- [Thiago / Marcelo / Mateus] Solucionar o erro de configuração do LineageOS para finalizar o ambiente de build no Moto G100.  
- [Thiago] Iniciar o rascunho da UI do Aplicativo.
- [George] Montar projeto inicial em protoboard



## 📅 03/10/2025 – Sprint 0 

**Presentes:** Marcelo, Thiago, Mateus

### ✅ Atividades Chave

* **Apresentação da Sprint 0:** Reunião inicial para alinhar o escopo do projeto e responsabilidades dos integrantes.
* **Planejamento de Equipe:** Definição de papéis e primeiras tarefas no GitHub Projects.

### ⚠️ Problemas Encontrados

* Nenhum problema técnico relevante registrado.

### 🔜 Próximos Passos

* [Todos] Configurar os ambientes de desenvolvimento (HAL, Driver e Firmware).

---

## 📅 06/10/2025 – Sprint 1 

**Presentes:** Amon, Thiago, Mateus, George

### ✅ Atividades Chave

* **Pesquisa HAL:** Investigação sobre a implementação da HAL no AOSP.
* **Estudo da Interface AIDL:** Análise da interface AIDL para compreender o método `transmit()` e o formato de dados.
* **Depuração do Driver:** Análise de logs `dmesg` e identificação do erro de *timeout* na transmissão.

### ⚠️ Problemas Encontrados

* Dificuldade inicial em compreender a estrutura da HAL e sua comunicação com o AOSP.
* Driver apresentando falha de comunicação devido a *Input/Output error* (timeout).

### 🔜 Próximos Passos

* [Amon] Investigar causas do *timeout* (baud rate e formato do pacote TX).
* [Thiago / Mateus] Continuar o estudo da AIDL e estruturar o modelo de comunicação HAL ↔ Driver.
* [George] Criação de um Fluxograma detalhado de Desenvolvimento do Projeto.

---

## 📅 08/10/2025 – Sprint 1

**Presentes:** Amon, Thiago, Mateus, George, Marcelo

### ✅ Atividades Chave

* **Reunião com Orientador:** Discussão com o professor Eduardo Souto sobre o andamento do projeto e priorização das atividades.
* **HAL:** Criação de nova interface de sensor IR baseada na HAL do AOSP.
* **Pesquisa Framework:** Estudo do funcionamento das classes `ConsumerIr` e `BnConsumerIr`.
* **Driver:** Correção do erro de *timeout* identificando diferença de baud rate (9600 → 115200). Implementação da função `ir_config_serial` no `usb_probe`.

### ⚠️ Problemas Encontrados

* Dificuldade na compreensão da estrutura interna do framework IR no AOSP.
* Falha de sincronização entre taxa de transmissão do driver e firmware.

### 🔜 Próximos Passos

* [Amon] Recompilar e testar o driver com baud rate corrigido.
* [Thiago / Mateus] Validar a criação e o registro da nova interface HAL no sistema.
* [George] Definir a utilizaao do receptor de IR no projeto

---

## 📅 10/10/2025 – Sprint 1

**Presentes:** Amon, Thiago, Mateus, Marcelo, George

### ✅ Atividades Chave

* **HAL:** Primeira implementação no `main.cpp`, tentativa de registro do serviço HAL e ajustes e testes de permissões SEPolicy.
* **Driver:** Compilação com correção de baud rate; comunicação estabelecida, mas com erro de parsing do firmware (`[ERR] use: TX <freqHz>`).

### ⚠️ Problemas Encontrados

* Erros de compilação da HAL e falhas no registro do serviço via ServiceManager.
* Driver retornando erro de parsing devido ao formato incorreto da string TX.

### 🔜 Próximos Passos

* [Mateus] Corrigir a formatação da string enviada pela HAL.
* [Amon] Ajustar a função de parsing do firmware.
* [Thiago] Revisar políticas SEPolicy da HAL.
* [George] Levantamento de requisitos para construção de um hardware com maior alcance do sunal de IR.

---

## 📅 13/10/2025 – Sprint 2 

**Presentes:** Amon, Thiago, Mateus, George

### ✅ Atividades Chave

* **Reunião com Orientador:** Alinhamento geral com o professor Eduardo Souto.
* **HAL:** Validação da execução no `adb shell` e verificação dos logs de inicialização (`IR HAL starting...`).
* **Driver:** Refatoração da função `usb_send_cmd_ir` com uso de buffers e ponteiros para leitura de pacotes fragmentados.

### ⚠️ Problemas Encontrados

* Falhas persistentes na política SEPolicy da HAL.
* Logs incompletos devido à inicialização parcial do serviço IR.

### 🔜 Próximos Passos

* [Amon / Mateus] Testar integração HAL ↔ Driver com novo formato TX.
* [Thiago] Revisar e corrigir SEPolicy.
* [George] Correções de bugs no firmware.

---

## 📅 15/10/2025 – Sprint 2 

**Presentes:** Amon, Thiago, Mateus

### ✅ Atividades Chave

* **Driver:** Criação da função `run_direct_test` no `usb_probe` para depuração independente da HAL.
* **HAL:** Primeira execução bem-sucedida com `ps -A | grep ir-service`.
* **Driver / Firmware:** Testes de hardware e comunicação direta.

### ⚠️ Problemas Encontrados

* Necessidade de um aplicativo Android para testes da HAL.
* Inconsistências entre logs de retorno do driver e HAL.

### 🔜 Próximos Passos

* [Mateus] Desenvolver app de teste (IrHalApp).
* [Amon] Validar função `run_direct_test`.
* [Thiago] Preparar ambiente de integração com hardware real.

---

## 📅 17/10/2025 – Sprint 2 

**Presentes:** Amon, Thiago, Mateus

### ✅ Atividades Chave

* **Driver:** Validação do bug de parsing resolvido (`[OK] TX`).
* **App:** Início do desenvolvimento do app de teste em Java.
* **Hardware:** Testes de controle do Datashow utilizando o driver.

### ⚠️ Problemas Encontrados

* App apresentando erro de execução em `transmit()`.

### 🔜 Próximos Passos

* [Mateus] Corrigir erro no app de teste.
* [Amon] Revisar fluxo de logs do driver.

---

## 📅 20/10/2025 – Sprint 2

**Presentes:** Amon, Thiago, Mateus

### ✅ Atividades Chave

* **HAL:** `transmit()` funcionando corretamente, com logs em tempo real no `logcat`.
* **Driver:** Início da refatoração da arquitetura do app (migração para `HomeActivity` + `DeviceActivity`).
* **Infra:** Instalação do AOSP e criação do produto Kraken para testes.

### ⚠️ Problemas Encontrados

* Arquivo `/data/vendor/ir/last_cmd` não criado por restrições SELinux.

### 🔜 Próximos Passos

* [Amon] Prosseguir na reestruturação do app.
* [George] Desenvolvimento de um segundo prototipo para substituir a necessidade de utilizar o data show.
---

## 📅 22/10/2025 – Sprint 2 

**Presentes:** Amon, Thiago, Mateus, George, Marcelo

### ✅ Atividades Chave

* **Reunião com Orientador:** Revisão de status e próximos marcos do projeto.
* **HAL:** Testes de escrita no sysfs, enfrentando erros de permissão.
* **Driver:** Testes de integração HAL ↔ Driver.
* **App:** Criação do banco de dados Room com `IrCommand`, `IrCommandDAO` e `IrCommandDatabase`.

### ⚠️ Problemas Encontrados

* Erros de permissão SELinux impedindo escrita no sysfs.

### 🔜 Próximos Passos

* [Mateus / Thiago] Ajustar regras SEPolicy.
* [Amon] Implementar interface de cadastro de comandos no app.

---

## 📅 29/10/2025 – Sprint 3 

**Presentes:** Amon, Thiago, Mateus

### ✅ Atividades Chave

* **Reunião com Orientador:** Alinhamento de metas da Sprint 3.
* **HAL:** Escrita no sysfs concluída, com análise do payload e logs.
* **Driver:** Ajustes na HAL e testes de controle do Datashow.
* **App:** Implementação da persistência e pop-ups de edição (`AlertDialog` e `CommandAdapter`).

### ⚠️ Problemas Encontrados

* Erros na concatenação da string enviada pela HAL, divergente do formato esperado pelo driver.

### 🔜 Próximos Passos

* [Mateus / Thiago] Corrigir formatação da mensagem TX.
* [Amon] Melhorar sincronização da UI com o banco de dados.

---

## 📅 31/10/2025 – Sprint 3 

**Presentes:** Amon, Thiago, Mateus

### ✅ Atividades Chave

* **HAL:** Integração completa do fluxo APP → Framework → HAL → sysfs, validada com logs no emulador.
* **App:** Correção do bug de refresh da `ListView`.

### ⚠️ Problemas Encontrados

* Divergência entre permissões do emulador e do hardware físico.

### 🔜 Próximos Passos

* [Mateus] Testar HAL em ambiente físico.
* [Amon / Thiago] Preparar release do app para demonstração final.

---

## 📅 03/11/2025 – Sprint 3

**Presentes:** Amon, Thiago, Mateus

### ✅ Atividades Chave

* **Reunião com Orientador:** Revisão dos resultados da integração completa.
* **HAL e App:** Ajustes finais da comunicação HAL ↔ Driver ↔ App no emulador.
* **App:** Implementação da funcionalidade de pesquisa (`SearchView`) na `HomeActivity` e `DeviceActivity`.

### ⚠️ Problemas Encontrados

* Pequenas divergências nos logs de integração final.

### 🔜 Próximos Passos

* [Todos] Preparar documentação e relatório técnico final do projeto DevTitans IR.
* [Amon / Mateus / Thiago] Consolidar documentação da HAL e App na Wiki.
* [Thiago] Validar testes com hardware físico.

# Diário de Desenvolvimento - Etapa Final (REC e Integração Avançada)

Este documento registra as atividades, o progresso, os problemas e as soluções da equipe durante a implementação do fluxo de recepção e integração final do projeto.

---

## 📅 05/11/2025 - Sprint 4

**Presentes:** Amon, Thiago, Mateus, George, Marcelo

### ✅ Atividades Chave
* **Gestão:** Realização da **Apresentação Parcial do Projeto**.
* **Planejamento:** Definição da estratégia para a implementação do fluxo de leitura (Hardware → App), que não existia até o momento.

### ⚠️ Problemas Encontrados
* N/A.

### 🔜 Próximos Passos
* Iniciar a implementação do Driver de Kernel com foco exclusivo em recepção.

---

## 📅 07/11/2025 - Sprint 4

**Presentes:** Amon, Thiago, Mateus, George

### ✅ Atividades Chave
* **Driver (Kernel):** Mudança de estratégia de leitura. Abandono da tentativa de leitura assíncrona contínua para o modelo orientado a eventos.
* **Sysfs:** Implementação do comando de gatilho `LAST_RECV` no novo nó `/sys/kernel/infrared/receive`.
* **Firmware:** Adaptação da lógica de loop para responder apenas quando solicitado pelo gatilho, evitando flood na serial.

### ⚠️ Problemas Encontrados
* **Condição de Corrida:** O Driver travava se o App tentasse ler (REC) enquanto enviava (TX), pois ambos usavam o mesmo barramento USB sem proteção.

### 🔜 Próximos Passos
* Implementar proteção de concorrência no Driver.

---

## 📅 10/11/2025 - Sprint 4

**Presentes:** Amon, Thiago, Mateus, George

### ✅ Atividades Chave
* **Driver (Segurança):** Implementação de `struct mutex ir_lock` envolvendo as chamadas USB para blindar o acesso ao dispositivo.
* **Framework:** Definição da interface `IConsumerIrService` com suporte a *callbacks*, necessária para avisar o App quando um sinal chegar.

### ⚠️ Problemas Encontrados
* **Estouro de Pilha (Stack Overflow):** Ao tentar aumentar o buffer de recepção para suportar sinais longos, o Kernel emitia *warnings* ou travava devido ao limite de tamanho de variáveis locais.

### 🔜 Próximos Passos
* Alterar a alocação de memória do Driver para a Heap (`kmalloc`).

---

## 📅 12/11/2025 - Sprint 4

**Presentes:** Amon, Thiago, Mateus, George

### ✅ Atividades Chave
* **Driver (Parsing):** Criação do **Scanner de Assinatura** (`REC ...`) para filtrar logs de debug que o firmware enviava misturado com os dados.
* **HAL:** Ajuste para ler a resposta limpa do Driver e encaminhar ao Framework.

### ⚠️ Problemas Encontrados
* O Framework Android não expõe nativamente classes de Callback para Apps de terceiros, dificultando a entrega do sinal recebido para a UI.

### 🔜 Próximos Passos
* Desenvolver solução de Reflection no App para acessar o Framework.

---

## 📅 14/11/2025 - Sprint 4

**Presentes:** Amon, Thiago, Mateus, George


### ✅ Atividades Chave
* **App (UI):** Criação da interface de "Aprendizado", com layout alternando entre `ProgressBar` (aguardando hardware) e Formulário de Edição.
* **Framework:** Alteração crítica: Mudança da definição do `LearnCallback` de `abstract class` para `interface`, permitindo a interceptação pelo App.

### ⚠️ Problemas Encontrados
* A UI do App ficava congelada (ANR) enquanto aguardava a resposta do Driver, que pode levar alguns segundos.

### 🔜 Próximos Passos
* Implementar gerenciamento de Threads no App.

---

## 📅 17/11/2025 - Sprint 5

**Presentes:** Amon, Thiago, Mateus, George

### ✅ Atividades Chave
* **App (Logic):** Implementação do **Dynamic Proxy** (`InvocationHandler`). O App agora cria uma instância da interface do Framework em tempo de execução para receber o sinal IR.

### ⚠️ Problemas Encontrados
* Código do App ficou acoplado e difícil de manter com muitas chamadas de Reflection misturadas à Activity.

### 🔜 Próximos Passos
* Refatorar o código do App.

---

## 📅 19/11/2025 - Sprint 5

**Presentes:** Amon, Thiago, Mateus, George


### ✅ Atividades Chave
* **App (Refatoração):** Separação em camadas (`IrSignal` DTO, `IrLearningListener`).
* **Concorrência:** Uso de `ExecutorService` para chamadas de Threads secundárias e `Handler` para atualizar a UI, garantindo fluidez.

### ⚠️ Problemas Encontrados
* Dificuldade em gerenciar o ciclo de vida: se o usuário saísse da tela durante a leitura, o driver continuava ocupado. Adicionado `stopLearning` no `onStop`.

### 🔜 Próximos Passos
* Finalizar as funcionalidades de gerenciamento de dispositivos.

---

## 📅 21/11/2025 - Sprint 5

**Presentes:** Amon, Thiago, Mateus, George

### ✅ Atividades Chave
* **App (CRUD):** Implementação de Editar e Excluir dispositivos na tela inicial.
* **Banco de Dados:** Atualização das queries do Room para suportar as novas operações.

### ⚠️ Problemas Encontrados
* **Desafio Extra:** Tentativa de implementar funcionalidade adicional de aprendizagem de sinais IR, mas constatou-se inviabilidade técnica de conclusão dentro do prazo restante devido à complexidade da integração entre HAL e Framework atuais.

### 🔜 Próximos Passos
* Documentação e encerramento.

---

## 📅 24/11/2025 - Sprint 5

**Presentes:** Amon, Thiago, Mateus, George

### ✅ Atividades Chave
* **Apresentação:** Finalização dos slides, destacando a solução de Proxy Dinâmico e a robustez do Driver.

### ⚠️ Problemas Encontrados
* N/A.

### 🔜 Próximos Passos
* Entrega final e apresentação do projeto.

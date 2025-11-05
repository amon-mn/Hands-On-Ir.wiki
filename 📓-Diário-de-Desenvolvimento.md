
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



## 📅 03/10/2025 – Sprint 0 (Planejamento)

**Presentes:** Marcelo, Thiago, Mateus

### ✅ Atividades Chave

* **Apresentação da Sprint 0:** Reunião inicial para alinhar o escopo do projeto e responsabilidades dos integrantes.
* **Planejamento de Equipe:** Definição de papéis e primeiras tarefas no GitHub Projects.

### ⚠️ Problemas Encontrados

* Nenhum problema técnico relevante registrado.

### 🔜 Próximos Passos

* [Todos] Configurar os ambientes de desenvolvimento (HAL, Driver e Firmware).
* [Amon / Mateus] Documentar o fluxo de comunicação entre HAL e Driver.

---

## 📅 06/10/2025 – Sprint 1 (Conexão Core Mínima)

**Presentes:** Amon, Thiago, Mateus, George

### ✅ Atividades Chave

* **Pesquisa HAL (Thiago):** Investigação sobre a implementação da HAL no AOSP.
* **Estudo da Interface AIDL (Mateus):** Análise da interface AIDL para compreender o método `transmit()` e o formato de dados.
* **Depuração do Driver (Amon):** Análise de logs `dmesg` e identificação do erro de *timeout* na transmissão.

### ⚠️ Problemas Encontrados

* Dificuldade inicial em compreender a estrutura da HAL e sua comunicação com o AOSP.
* Driver apresentando falha de comunicação devido a *Input/Output error* (timeout).

### 🔜 Próximos Passos

* [Amon] Investigar causas do *timeout* (baud rate e formato do pacote TX).
* [Thiago / Mateus] Continuar o estudo da AIDL e estruturar o modelo de comunicação HAL ↔ Driver.

---

## 📅 08/10/2025 – Sprint 1 (Reunião de Alinhamento)

**Presentes:** Amon, Thiago, Mateus, George, Marcelo

### ✅ Atividades Chave

* **Reunião com Orientador:** Discussão com o professor Eduardo Souto sobre o andamento do projeto e priorização das atividades.
* **HAL (Thiago):** Criação de nova interface de sensor IR baseada na HAL do AOSP.
* **Pesquisa Framework (Mateus):** Estudo do funcionamento das classes `ConsumerIr` e `BnConsumerIr`.
* **Driver (Amon):** Correção do erro de *timeout* identificando diferença de baud rate (9600 → 115200). Implementação da função `ir_config_serial` no `usb_probe`.

### ⚠️ Problemas Encontrados

* Dificuldade na compreensão da estrutura interna do framework IR no AOSP.
* Falha de sincronização entre taxa de transmissão do driver e firmware.

### 🔜 Próximos Passos

* [Amon] Recompilar e testar o driver com baud rate corrigido.
* [Thiago / Mateus] Validar a criação e o registro da nova interface HAL no sistema.

---

## 📅 10/10/2025 – Sprint 1 (Correções e Integração)

**Presentes:** Amon, Thiago, Mateus, George, Marcelo

### ✅ Atividades Chave

* **HAL (Thiago):** Ajustes e testes de permissões SEPolicy.
* **HAL (Mateus):** Primeira implementação no `main.cpp` e tentativa de registro do serviço HAL.
* **Driver (Amon):** Compilação com correção de baud rate; comunicação estabelecida, mas com erro de parsing do firmware (`[ERR] use: TX <freqHz>`).

### ⚠️ Problemas Encontrados

* Erros de compilação da HAL e falhas no registro do serviço via ServiceManager.
* Driver retornando erro de parsing devido ao formato incorreto da string TX.

### 🔜 Próximos Passos

* [Mateus] Corrigir a formatação da string enviada pela HAL.
* [Amon] Ajustar a função de parsing do firmware.
* [Thiago] Revisar políticas SEPolicy da HAL.

---

## 📅 13/10/2025 – Sprint 2 (Integração Ponta-a-Ponta)

**Presentes:** Amon, Thiago, Mateus, George, Marcelo

### ✅ Atividades Chave

* **Reunião com Orientador:** Alinhamento geral com o professor Eduardo Souto.
* **HAL (Mateus):** Validação da execução no `adb shell` e verificação dos logs de inicialização (`IR HAL starting...`).
* **Driver (Amon):** Refatoração da função `usb_send_cmd_ir` com uso de buffers e ponteiros para leitura de pacotes fragmentados.

### ⚠️ Problemas Encontrados

* Falhas persistentes na política SEPolicy da HAL.
* Logs incompletos devido à inicialização parcial do serviço IR.

### 🔜 Próximos Passos

* [Amon / Mateus] Testar integração HAL ↔ Driver com novo formato TX.
* [Thiago] Revisar e corrigir SEPolicy.

---

## 📅 15/10/2025 – Sprint 2 (Depuração e Testes)

**Presentes:** Amon, Thiago, Mateus, George, Marcelo

### ✅ Atividades Chave

* **Driver (Amon):** Criação da função `run_direct_test` no `usb_probe` para depuração independente da HAL.
* **HAL (Mateus):** Primeira execução bem-sucedida com `ps -A | grep ir-service`.
* **Driver / Firmware (Thiago):** Testes de hardware e comunicação direta.

### ⚠️ Problemas Encontrados

* Necessidade de um aplicativo Android para testes da HAL.
* Inconsistências entre logs de retorno do driver e HAL.

### 🔜 Próximos Passos

* [Mateus] Desenvolver app de teste (IrHalApp).
* [Amon] Validar função `run_direct_test`.
* [Thiago] Preparar ambiente de integração com hardware real.

---

## 📅 17/10/2025 – Sprint 2 (Validação Driver/Firmware)

**Presentes:** Amon, Thiago, Mateus, George

### ✅ Atividades Chave

* **Driver (Amon):** Validação do bug de parsing resolvido (`[OK] TX`).
* **App (Mateus):** Início do desenvolvimento do app de teste em Java.
* **Hardware (Thiago):** Testes de controle do Datashow utilizando o driver.

### ⚠️ Problemas Encontrados

* App apresentando erro de execução em `transmit()`.

### 🔜 Próximos Passos

* [Mateus] Corrigir erro no app de teste.
* [Amon] Revisar fluxo de logs do driver.

---

## 📅 20/10/2025 – Sprint 2 (Refatoração e Logs)

**Presentes:** Amon, Thiago, Mateus, George, Marcelo

### ✅ Atividades Chave

* **HAL (Mateus):** `transmit()` funcionando corretamente, com logs em tempo real no `logcat`.
* **Driver (Amon):** Início da refatoração da arquitetura do app (migração para `HomeActivity` + `DeviceActivity`).
* **Infra (Thiago):** Instalação do AOSP e criação do produto Kraken para testes.

### ⚠️ Problemas Encontrados

* Arquivo `/data/vendor/ir/last_cmd` não criado por restrições SELinux.

### 🔜 Próximos Passos

* [Mateus / Thiago] Ajustar permissões SEPolicy.
* [Amon] Prosseguir na reestruturação do app.

---

## 📅 22/10/2025 – Sprint 2 (Integração HAL ↔ App)

**Presentes:** Amon, Thiago, Mateus, George, Marcelo

### ✅ Atividades Chave

* **Reunião com Orientador:** Revisão de status e próximos marcos do projeto.
* **HAL (Mateus):** Testes de escrita no sysfs, enfrentando erros de permissão.
* **Driver (Thiago):** Testes de integração HAL ↔ Driver.
* **App (Amon):** Criação do banco de dados Room com `IrCommand`, `IrCommandDAO` e `IrCommandDatabase`.

### ⚠️ Problemas Encontrados

* Erros de permissão SELinux impedindo escrita no sysfs.

### 🔜 Próximos Passos

* [Mateus / Thiago] Ajustar regras SEPolicy.
* [Amon] Implementar interface de cadastro de comandos no app.

---

## 📅 29/10/2025 – Sprint 3 (Estabilidade e App)

**Presentes:** Amon, Thiago, Mateus

### ✅ Atividades Chave

* **Reunião com Orientador:** Alinhamento de metas da Sprint 3.
* **HAL (Mateus):** Escrita no sysfs concluída, com análise do payload e logs.
* **Driver (Thiago):** Ajustes na HAL e testes de controle do Datashow.
* **App (Amon):** Implementação da persistência e pop-ups de edição (`AlertDialog` e `CommandAdapter`).

### ⚠️ Problemas Encontrados

* Erros na concatenação da string enviada pela HAL, divergente do formato esperado pelo driver.

### 🔜 Próximos Passos

* [Mateus / Thiago] Corrigir formatação da mensagem TX.
* [Amon] Melhorar sincronização da UI com o banco de dados.

---

## 📅 31/10/2025 – Sprint 3 (Integração Final)

**Presentes:** Amon, Thiago, Mateus

### ✅ Atividades Chave

* **HAL (Thiago):** Ajustes finais e correção da implementação para uso da HAL do `android.hardware.ir-service`.
* **HAL (Mateus):** Integração completa do fluxo APP → Framework → HAL → sysfs, validada com logs no emulador.
* **App (Amon):** Correção do bug de refresh da `ListView`.

### ⚠️ Problemas Encontrados

* Divergência entre permissões do emulador e do hardware físico.

### 🔜 Próximos Passos

* [Mateus] Testar HAL em ambiente físico.
* [Amon / Thiago] Preparar release do app para demonstração final.

---

## 📅 03/11/2025 – Sprint 3 (Encerramento e Revisão)

**Presentes:** Amon, Thiago, Mateus

### ✅ Atividades Chave

* **Reunião com Orientador:** Revisão dos resultados da integração completa.
* **HAL e App (Thiago, Mateus):** Ajustes finais da comunicação HAL ↔ Driver ↔ App no emulador.
* **App (Amon):** Implementação da funcionalidade de pesquisa (`SearchView`) na `HomeActivity` e `DeviceActivity`.

### ⚠️ Problemas Encontrados

* Pequenas divergências nos logs de integração final.

### 🔜 Próximos Passos

* [Todos] Preparar documentação e relatório técnico final do projeto DevTitans IR.
* [Mateus / Amon] Consolidar documentação da HAL e App na Wiki.
* [Thiago] Validar testes com hardware físico.

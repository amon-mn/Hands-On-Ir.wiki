
Este documento registra as atividades, o progresso, os problemas e as soluções da equipe em cada aula de desenvolvimento.

---

## 📅 28/09/2025 - Aula 1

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

## 📅 01/10/2025 - Aula 2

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

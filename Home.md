# 💡 DevTITANS - Projeto Final: Emissor IR Customizado

Este projeto é a entrega final da capacitação em **Sistemas Embarcados (DevTITANS)** e foca na integração de um hardware emissor de Infravermelho (IR) com o **AOSP (Android Open Source Project)**.  
O desafio central é construir uma solução completa de ponta a ponta, desde o hardware (**ESP32**) até a aplicação Android, utilizando a arquitetura de **HAL (Hardware Abstraction Layer)** e um **Driver de Kernel customizado** que se comunica via `sysfs`.

---

## 🧑‍💻 Membros da Equipe e Funções

| Papel                                | Membro             | Foco Principal                                                                     |
|--------------------------------------|--------------------|------------------------------------------------------------------------------------|
| Engenheiro de Framework e Pesquisa   | **Amon Menezes**   | Pesquisa AOSP, Alinhamento de Arquitetura e Estrutura do Projeto.                  |
| Engenheiro de Kernel e SELinux       | **Marcelo Araújo** | Driver Customizado (`sysfs`), Comunicação Serial e Políticas SELinux.              |
| Engenheiro de HAL                    | **Mateus de Jesus**| Implementação C++ da `ConsumerIrHal` e Tradução de Comandos para o Kernel.         |
| Engenheiro de Hardware e Firmware    | **George D'Paula** | Montagem do protótipo (ESP32 + LED IR) e desenvolvimento do Firmware de modulação. |
| Engenheiro de Aplicação e Integração | **Thiago Vítor**   | Desenvolvimento do App Android (`ConsumerIrManager`) e Testes de Ponta a Ponta.    |

---

## 🗓️ Cronograma dos Ciclos (Roadmap)

Nosso projeto está dividido em **5 Sprints**, focando em entregas funcionais a cada ciclo, com duas apresentações chaves para o Sponsor **Daniel Finimundi**.

| Ciclo/Sprint | Período        | Foco Principal                                | Ponto Chave de Entrega (Marco)                                     |
|--------------|----------------|-----------------------------------------------|--------------------------------------------------------------------|
| Sprint 0     | 22/09 – 03/10  | Setup & Planejamento                          | Protocolos de Comunicação (HAL ↔ Kernel e Kernel ↔ Hardware)       |
| Sprint 1     | 06/10 – 17/10  | Conexão Core Mínima                           | Pipeline de Teste Funcional (App → ESP32/Ping) estabelecido.       |
| Sprint 2     | 20/10 – 31/10  | Transmissão Mínima                            | Sucesso na Transmissão IR Simples. **APRESENTAÇÃO PARCIAL (31/10)**|
| Sprint 3     | 03/11 – 14/11  | Estabilidade & SELinux                        | SELinux Configurado e Gerenciamento de Buffer Implementado.        |
| Sprint 4     | 17/11 – 26/11  | Produto Final & Testes                        | App completo e Testes validados nos 3 Dispositivos Reais.          | |**APRESENTAÇÃO FINAL (26/11)** |

---

## 🔗 Páginas da Wiki

- [[Diário de Desenvolvimento]]
- [[Documentação de Testes e Explorações]]
- [[Guias e Procedimentos]]

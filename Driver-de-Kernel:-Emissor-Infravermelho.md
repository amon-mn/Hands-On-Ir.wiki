## Visão Geral

Este driver de kernel Linux (`ir_remote`) tem como objetivo realizar a comunicação bidirecional via **USB** com o firmware do **ESP32**, responsável por acionar fisicamente o emissor e o receptor infravermelho.

O driver atua como uma ponte entre a **HAL do Android** e o **Hardware**, permitindo:
1.  **Transmitir (TX):** Enviar comandos infravermelhos para serem emitidos.
2.  **Receber (RECV):** Buscar o último sinal infravermelho capturado pelo sensor.

### Interface Sysfs

O acesso ao driver é realizado através de dois arquivos (nós) criados no sistema de arquivos virtual:

* **Envio:** `/sys/kernel/infrared/transmit` (Leitura/Escrita)
* **Recepção:** `/sys/kernel/infrared/receive` (Leitura/Escrita)

---

## Estrutura e Fluxo do Driver

#### 1. Inicialização e Configuração
* **`usb_probe()`**: Detecta o dispositivo USB (VendorID `0x10C4`, ProductID `0xEA60`), configura a interface, aloca buffers dinamicamente e inicializa o **Mutex** (`ir_lock`) para garantir a segurança da comunicação.
* **`ir_config_serial()`**: Envia comandos de controle USB para configurar a interface UART. O *baud rate* é fixado em **115200** para garantir compatibilidade com o ESP32.

#### 2. Transmissão (TX)
O fluxo de transmissão é síncrono e protegido:

* **`attr_store_transmit()`**: Função acionada ao escrever no arquivo `transmit`.
    1.  Valida o formato do comando (deve terminar em `\n`).
    2.  Bloqueia o Mutex (`mutex_lock`).
    3.  Chama `usb_send_cmd_ir()`.
    4.  Libera o Mutex (`mutex_unlock`).

* **`usb_send_cmd_ir()`**:
    1.  Envia a string (ex: `TX 38000 ...`) para o endpoint **bulk OUT**.
    2.  Aguarda resposta no endpoint **bulk IN**.
    3.  Verifica se a resposta contém o prefixo de sucesso (`[OK]`).

#### 3. Recepção (REC)
Para evitar travamentos e timeouts de leitura na thread principal, a recepção utiliza um fluxo de duas etapas:

* **`attr_store_receive()` (O Gatilho)**:
    Acionado ao escrever o comando `LAST_RECV` no arquivo `receive`.
    1.  Bloqueia o Mutex.
    2.  Chama a função interna de busca.
    3.  Se bem-sucedido, armazena o resultado limpo no buffer interno (`cached_recv_buffer`).
    4.  Libera o Mutex.

* **`usb_request_last_recv()` (Lógica de Filtro)**:
    Implementa a robustez da comunicação com o firmware:
    * Envia o comando de solicitação.
    * Lê os dados do USB de forma acumulativa (lidando com fragmentação de pacotes USB).
    * **Filtro de Assinatura:** Ignora logs de debug (ex: `[DBG]`, `n=...`, `[OK]`) varrendo o buffer até encontrar uma linha que inicie estritamente com `"REC "`.

* **`attr_show_receive()` (A Leitura)**:
    Acionado ao ler o arquivo (`cat`). Retorna imediatamente o conteúdo limpo armazenado no buffer interno.

---

## Alterações Técnicas Recentes

#### 1. Controle de Concorrência (Mutex)
Foi introduzida a estrutura `struct mutex ir_lock`.
* **Motivo:** Impede condições de corrida críticas onde o App poderia tentar ler (RX) no exato momento em que o usuário tenta enviar (TX), o que causaria corrupção de dados ou erros de protocolo (`-EBUSY`) no endpoint USB único.

#### 2. Gerenciamento de Memória (Alocação Dinâmica)
Substituição de vetores estáticos grandes (na *Stack*) por alocação dinâmica (`kmalloc` / `kfree`).
* **Motivo:** Resolve avisos de compilação do Kernel (*frame size larger than 1024 bytes*) e previne *Stack Overflow* (Kernel Panic), garantindo que o driver possa manipular buffers de comando sem estourar a pilha de execução limitada do kernel.

#### 3. Filtragem e Robustez na Leitura
Implementação de lógica de **Scanner de Linhas** na recepção.
* **Motivo:** O firmware atual é "verboso" e envia mensagens de status antes dos dados reais. O driver agora possui inteligência para descartar esse "lixo" inicial e extrair cirurgicamente apenas a linha de dados IR (`REC ...`), garantindo que a HAL receba um formato limpo.

---

## Guia de Uso e Testes

Para testar o driver diretamente via terminal (adb shell ou Linux):

#### 1. Enviando um Sinal (TX)
Escreva o comando formatado no arquivo de transmissão.

```bash
echo "TX 38000 9000 4500 560 560 560 560" > /sys/kernel/infrared/transmit
```

#### 2. Recebendo um Sinal (RX)
O processo exige duas etapas: Solicitar (Trigger) e Ler.

##### Passo A: Solicitar atualização

```bash
echo "LAST_RECV" > /sys/kernel/infrared/receive
```

O comando retorna sem erro se o driver conseguiu comunicar com o hardware e filtrar o dado.

##### Passo B: Ler o dado armazenado

```bash
cat /sys/kernel/infrared/receive
```

Saída esperada (exemplo):

```bash
REC 38000 9050,4450,600,1600,600,1600...
```

#### 3. Monitoramento (Logs)
Para ver o fluxo interno, alocação de memória e filtragem de debug:

```bash
dmesg -w | grep IR_REMOTE
```

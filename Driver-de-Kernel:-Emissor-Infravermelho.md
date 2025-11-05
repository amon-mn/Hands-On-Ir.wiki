## Função principal

O driver tem como objetivo receber comandos vindos da HAL e transmiti-los via **USB** para o firmware do **ESP32**, responsável por acionar fisicamente o emissor infravermelho.
O acesso é feito pelo arquivo sysfs:

```
/sys/kernel/infrared/transmit
```

Quando um comando `TX <frequência> <vetor_de_pulso>` é escrito nesse arquivo, o driver envia o conteúdo formatado para o dispositivo USB conectado.

---

## Estrutura do driver

* **usb_probe()**
  Detecta o dispositivo USB, configura a interface, localiza os endpoints de leitura e escrita e inicializa buffers.

* **ir_config_serial()**
  Configura a comunicação serial da interface USB.
  O baud rate foi ajustado para **115200**, pois valores incorretos impediam o envio de dados para o ESP32.

* **attr_store()**
  Função acionada quando algo é escrito no sysfs.
  Recebe a linha de comando, verifica se segue o formato correto (`TX freq pulsos`), e encaminha o conteúdo para `usb_send_cmd_ir()`.

* **usb_send_cmd_ir()**
  Envia o comando para o firmware por meio da porta USB (endpoint bulk OUT).
  O formato do envio é textual, exemplo:

  ```
  TX 38000 560 560 560 1690 ...
  ```

  Depois, tenta ler uma confirmação de resposta (`[OK]` ou `[ERR]`) pelo endpoint bulk IN.

* **attr_show()**
  Retorna a última linha enviada com sucesso (armazenada como histórico interno).

* **usb_disconnect()**
  Libera os recursos, remove o nó sysfs e desaloca buffers quando o dispositivo é desconectado.

---

## Alterações recentes

1. **Baud rate fixado em 115200**

   * Corrigido para garantir comunicação estável.
   * Antes estava em valor incorreto e o firmware não recebia os comandos.

2. **Substituição de `<linux/minmax.h>` por `<linux/kernel.h>`**

   * Necessário para compatibilidade com o ambiente **LineageOS/AOSP**, já que `minmax.h` não estava sendo reconhecido na build.
   * A mudança mantém acesso a `min()` e `max()` normalmente.

3. **Tratamento de erros e respostas**

   * Implementada checagem de resposta `[OK] TX` para confirmar o sucesso do envio.
   * Em falha, retorna `-EIO` para o log do kernel.
   * Timeout ajustado com tentativas limitadas e pequeno `msleep()` para evitar travamentos.

---

## Exemplo de uso

Envio direto pelo sysfs:

```bash
echo "TX 38000 9000 4500 560 560 560 560" > /sys/kernel/infrared/transmit
```

Verificar última linha transmitida:

```bash
cat /sys/kernel/infrared/transmit
```

Logs no kernel:

```bash
dmesg | grep IR_EMITTER
```

Saída esperada:

```
<img width="649" height="274" alt="image" src="https://github.com/user-attachments/assets/aa45edb1-d1ad-47fb-94f9-48d06b92a791" />

```

## Próximos passos — Receptor

Será adicionado o suporte para **recepção de sinais** infravermelhos capturados pelo firmware.

### Objetivo

Criar um novo nó sysfs para leitura de dados do ESP32:

```
/sys/kernel/infrared/receive
```


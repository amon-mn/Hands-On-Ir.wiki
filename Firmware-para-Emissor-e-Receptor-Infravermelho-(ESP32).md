## Contexto

Recebemos um firmware previamente desenvolvido pela equipe anterior (segundo **Mateus Prestes**), no qual o **emissor** e o **receptor** infravermelho já estavam conectados a um **ESP32**.
A conexão física segue o esquema da imagem abaixo:

<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/21565d9a-2488-4475-92a1-ad8cf256b3ee" />

* **Receptor IR**: GPIO **4**
* **Emissor IR (LED infravermelho)**: GPIO **23**
* **LED de teste adicional**: utilizado para indicar transmissão (simula sinal ativo quando o comando é enviado)

Como não tínhamos um aparelho com sensor infravermelho disponível para testes, o LED foi usado para **simular a emissão** (por exemplo: `TX 38000 1` → LED ligado, `TX 38000 0` → LED desligado).

---

## Arquitetura do Firmware

O firmware é dividido em **dois códigos principais**:

### 1. Receptor (`receptor.ino`)

Responsável por **capturar sinais IR** emitidos por controles remotos e **registrar a sequência de pulsos** (vetor de tempos) e a **frequência** do sinal portador.

* Usa a biblioteca `IRremoteESP8266` (`IRrecv`).
* Lê o sinal no **pino 4**.
* Decodifica o sinal em formato **raw (pulsos de ON/OFF)**.
* Exibe via **Serial** os valores capturados (exemplo: `[560, 1690, 560, 560, ...]`).
* Essa sequência é **copiada manualmente** para o emissor ou para o driver do kernel no AOSP, servindo de base para o vetor de teste.

Função principal:

```cpp
decode_results results;
if (irrecv.decode(&results)) {
    // Captura o vetor de pulsos
    Serial.println(resultToTimingInfo(&results));
    irrecv.resume();
}
```
<img width="716" height="267" alt="image" src="https://github.com/user-attachments/assets/de116ea0-6325-460e-a8ba-c48d28ab1729" />

---

### 2. Emissor (`emissor.ino`)

Responsável por **enviar sinais IR** a partir dos dados recebidos via serial (ou HAL no Android, no futuro).

* Usa a biblioteca `IRremoteESP8266` (`IRsend`).
* Envia pulsos pelo **pino 23**.
* Interpreta comandos do tipo:

  ```
  TX <frequência> <vetor_de_pulsos>
  ```

  Exemplo:

  ```
  TX 38000 560 1690 560 560 560 560 ...
  ```
* Liga o **LED de teste** junto com a emissão para indicar transmissão.
* Realiza o envio de pulsos usando `sendRaw()`:

  ```cpp
  irsend.sendRaw(pulsos, tamanho, frequencia);
  ```
<img width="348" height="121" alt="image" src="https://github.com/user-attachments/assets/a55b0cfb-5e6b-4933-9c97-2f1a54bc490b" />

---

## Integração com o Driver Linux

O **driver customizado** no AOSP escreve os comandos no arquivo:

```
/sys/kernel/infrared/transmit
```

Ao receber a linha `TX <frequência> <vetor>`, ele repassa ao **firmware do ESP32** pela comunicação USB.
O firmware interpreta o comando e chama `sendRaw()` para emitir o sinal no pino 23.

---

## Problemas em Andamento

O emissor está funcionando corretamente com protocolos **NEC**, mas apresenta falhas com **protocolos mais complexos**, como **TEC0** (utilizado em aparelhos de ar-condicionado, ex: marca GREEN).

Mesmo ao enviar o vetor completo de pulsos, o aparelho não responde.
O problema pode estar relacionado a:

* Limitação do `sendRaw()` para comprimentos muito longos (protocolos de AC chegam a >2000 pulsos);
* Incompatibilidade de **duty cycle** ou **frequência portadora**;
* Temporização incorreta do `delayMicroseconds()` durante pulsos longos.

Uma **pesquisa paralela** está sendo conduzida para corrigir o problema antes do término do projeto.

---

## Considerações Finais

Ainda não foi possível unir emissor e receptor em um único firmware sem conflitos.
Por ora, o foco permanece no **emissor**, já que ele é o componente diretamente integrado ao **driver customizado e à HAL do Android**.

O receptor segue sendo utilizado apenas para **capturar e registrar vetores** de sinais IR, que depois servem para testar transmissões.
# Hardware & Firmware - Projeto IR

Console de infravermelho baseado em ESP32, compatível 1:1 com o modelo de uso do `ConsumerIrManager.transmit(int carrierFrequency, int[] patternMicros)` do Android (AOSP).

O projeto usa:

- **ESP32 DevKit** como MCU principal (console via UART).
- **OLED SSD1306 128×32 I2C** para status.
- **LED IR** com estágio de potência usando **2N2222 (NPN)** e **fonte externa de 5 V**.
- **Receptor IR** ligado a um pino dedicado do ESP32.

---

## 1. Diagrama de ligações


![Diagrama de ligações – IR ASCII Console](
<img width="1981" height="1007" alt="IrProject_bb" src="https://github.com/user-attachments/assets/78799d2f-7374-46d8-af65-cc2bfc6bbb3d" />
IrProject_bb.png)

Visão geral do hardware:

- À esquerda: ESP32 DevKit alimentado via USB.
- Centro: OLED SSD1306 (I2C) e módulo receptor IR.
- Direita: LED IR acionado por transistor NPN e alimentado por 5 V externos (baterias AAA no exemplo).
- Barramentos de GND interligados (GND comum entre tudo).

---

## 2. Componentes principais

- **MCU**
  - ESP32 DevKit (UART, GPIOs, I2C).

- **Display**
  - OLED SSD1306 128×32, interface I2C, endereço `0x3C`.

- **Transmissor IR**
  - LED IR (940 nm típico).
  - Transistor NPN 2N2222.
  - Resistor de base (≈ 330–560 Ω).
  - Resistor de limitação de corrente do LED (≈ 100–150 Ω).

- **Receptor IR**
  - Módulo IR (demodulado) ligado ao pino de recepção do ESP32.

- **Alimentação**
  - ESP32: via USB do PC.
  - LED IR: fonte externa de 5 V (baterias AAA no exemplo).
  - **GND comum** entre ESP32, fonte 5 V e circuito do transistor.

---

## 3. Ligações em detalhe

### 3.1. ESP32

- **UART**
  - Usado como console ASCII:
    - `UART = Serial`
    - `BAUD = 115200`
  - Monitor serial em `115200-8N1`.

- **Pinos IR**
  - `IR_SEND_PIN = 2` → saída de dados para o estágio de potência do LED IR.
  - `IR_RECV_PIN = 14` → entrada do módulo receptor IR (`IrReceiver`).

### 3.2. OLED SSD1306 (I2C)

Conexões típicas:

- `VCC` → 3V3 do ESP32.  
- `GND` → GND do ESP32.  
- `SCL` → GPIO 22 (SCL padrão do ESP32).  
- `SDA` → GPIO 21 (SDA padrão do ESP32).  

No código:

- `SCREEN_WIDTH = 128`, `SCREEN_HEIGHT = 32`.
- `OLED_ADDR = 0x3C`.
- É usado um construtor com `RST = -1` (sem pino de reset dedicado).

O helper `show3()` mostra:

- Linha 1: título (ex.: “NEC”, “TRANSMIT”, “RECEBIDO”).
- Linha 2: parâmetros (frequência, código etc.).
- Linha 3: info adicional + contador `#packetCount`.

---

### 3.3. Estágio do LED IR (2N2222 + 5 V externos)

Objetivo: deixar o ESP32 apenas **controlar** o LED IR, e não alimentar diretamente a corrente do LED.

Conexões:

1. **Lado de potência**
   - `+5 V externo` → **resistor do LED** (100–150 Ω, ajustar conforme LED).  
   - Resistor → **ânodo** do LED IR.  
   - **Cátodo** do LED IR → **coletor** do 2N2222.  
   - **Emissor** do 2N2222 → **GND comum**.

2. **Lado de controle (base)**
   - `IR_SEND_PIN (GPIO 2)` → **resistor de base** (330–560 Ω) → **base** do 2N2222.  
   - (Opcional) **pull-down** da base: ~100 kΩ da base para GND para evitar acionamento flutuante.

3. **GND comum**
   - GND da fonte 5 V externo **interligado** com GND do ESP32.
   - Não ligar o **+5 V externo** diretamente ao 5V do ESP32; apenas compartilhar o GND.

### 3.4. Receptor IR

- Módulo receptor IR → `IR_RECV_PIN = 14`.
- GND do módulo → GND comum.
- VCC do módulo → 3.3 V ou 5 V (conforme o módulo; respeitar compatibilidade com o pino do ESP32).

O receptor é usado tanto para debug rápido quanto para implementar o comando **REC**, que captura o padrão em forma de lista de tempos.

---

## 4. Alinhamento com o ConsumerIrManager (Android)

No Android:

```java
void transmit(int carrierFrequencyHz, int[] patternMicros);
```

- `carrierFrequencyHz`: frequência da portadora em Hz (ex.: 38000).
- `patternMicros`: array de tempos em **microssegundos**, começando em ON e alternando ON/OFF.

Neste firmware, o console ASCII espelha exatamente esse contrato:

- Comando:

  ```text
  TX <freqHz> <us,us,...>
  ```

  Ex.:

  ```text
  TX 38000 9000,4500,560,560,560,560
  ```

  ↔ equivalente a:

  ```java
  transmit(38000, new int[]{9000,4500,560,560,560,560});
  ```

- Unidades são as mesmas:
  - Frequência em **Hz**.
  - Durações em **µs**, alternando ON/OFF.

Também existem atalhos:

- `NEC <HEX8>`  
  Gera internamente o padrão NEC e envia com `IrSender.sendNECMSB(code, 32)`.

- `RAW <b b b ...>`  
  Cada byte vira `byte * 50 µs` (macro `MICROS_PER_TICK` = 50), usando a última frequência transmitida (`lastFreqHz`).

---

## 5. Arquitetura do firmware (pontos-chave do código)

### 5.1. Constantes de hardware e segurança

```cpp
#define IR_SEND_PIN     2
#define IR_RECV_PIN     14
#define SCREEN_WIDTH    128
#define SCREEN_HEIGHT   32
#define OLED_ADDR       0x3C
#define UART            Serial
#define BAUD            115200

static const uint32_t MAX_XMIT_TIME_US   = 2000000UL;  // 2 s
static const uint16_t MAX_PATTERN_COUNT  = 256;
#ifndef MICROS_PER_TICK
  #define MICROS_PER_TICK 50
#endif
```

- **Limites de segurança**:
  - Padrão máximo: **2 s** de duração total.
  - Máx. **256 fatias** ON/OFF.
- Uso de `MICROS_PER_TICK = 50` para converter ticks do receptor IR em microsegundos.

### 5.2. Display: `show3()`

```cpp
static inline void show3(const String& l1, const String& l2 = "", const String& l3 = "") {
  ...
  display.print("#"); display.print(packetCount);
  display.display();
}
```

- Função utilitária para mostrar 3 linhas de texto.
- Sempre exibe no canto inferior direito o contador de pacotes `packetCount`.

### 5.3. Buffer de linha ASCII e parser

- `asciiBuf[512]` e `asciiLen` guardam a linha digitada no serial.
- No `loop()`, cada caractere lido é acumulado até encontrar `
`.
- Ao fechar a linha, a função `handleAsciiLine()`:
  - Faz `trim()` (remove espaços/CR/LF).
  - Separa em tokens (`argv[]`) usando `strtok`.
  - Decide qual comando chamar: `NEC`, `TX`, `RAW`, `HELP`, `LAST_RECV`.

---

## 6. Comandos implementados

### 6.1. `HELP`

```cpp
static void help() {
  UART.println(F("IR ASCII cmds:"));
  ...
}
```

- Lista os comandos disponíveis e exemplos rápidos.

### 6.2. `NEC <HEX8>` → `doNEC()`

```cpp
static void doNEC(const char* hex8) {
  ...
  IrSender.sendNECMSB(code, 32);
  packetCount++;
  show3("NEC", String(hex8), "enviado");
}
```

- Valida se o parâmetro tem 8 dígitos hex.
- Converte em `uint32_t` (`MSB first`).
- Usa `IrSender.sendNECMSB` para enviar.
- Atualiza o display e incrementa `packetCount`.

### 6.3. `TX <freqHz> <us,us,...>` → `doTX()`

```cpp
static void doTX(char* freqStr, char* listStr) {
  ...
  IrSender.enableIROut(kHz);
  IrSender.sendRaw(raw, count, kHz);
  lastFreqHz = freqHz;
  packetCount++;
  show3("TRANSMIT", fbuf, cbuf);
}
```

- Converte a frequência (`freqHz`) para `kHz` (arredondando).
- Faz o parse da lista `us,us,...`:
  - Constrói um vetor `raw[]` de `uint16_t`.
  - Soma total de µs para checar o limite de `MAX_XMIT_TIME_US`.
- Chama `sendRaw(raw, count, kHz)`.
- Salva `lastFreqHz` para uso posterior pelo comando `RAW`.

### 6.4. `RAW <b b b ...>` → `doRAW()`

```cpp
static void doRAW(int argc, char** argv) {
  ...
  raw[n++] = (uint16_t)(v * 50);
  ...
  IrSender.sendRaw(raw, n, kHz);
  show3("RAW(antigo)", String("n=") + n, "enviado");
}
```

- Aceita valores em decimal ou hex (`0x..`).
- Cada valor gera uma duração `valor * 50 µs`.
- Usa `lastFreqHz` como base para calcular `kHz`.
- Mantém os mesmos limites de tempo total (2 s) e tamanho de vetor.

### 6.5. Recepção: `REC` interno + `LAST_RECV`

```cpp
void doREC() {
  if (!IrReceiver.decode()) return;
  ...
  int n = snprintf(lastRecLine, sizeof(lastRecLine), "REC %lu ", (unsigned long)freq);
  ...
  hasLastRec = true;
  packetCount++;
  show3("RECEBIDO", fbuf, cbuf);
  UART.println(F("[OK] REC armazenado. Use LAST_RECV para ver."));
  IrReceiver.resume();
}
```

- `doREC()` é chamado em todo `loop()`:
  - Se algo foi recebido, converte cada entrada do buffer bruto (`rawbuf`) em microsegundos (`MICROS_PER_TICK`).
  - Monta uma string tipo:  
    `REC <freq> 9000,4500,560,560,...`
  - Armazena em `lastRecLine[]` e seta `hasLastRec = true`.

```cpp
void doPrintLastReceived() {
  if (!hasLastRec) {
    UART.println(F("[ERR] nenhum REC armazenado ainda"));
    return;
  }
  UART.println(lastRecLine);
}
```

- O comando `LAST_RECV` (via `handleAsciiLine()`) imprime a última linha `REC ...` capturada.

Isso permite:

1. Capturar um controle remoto físico.
2. Copiar a linha `REC ...`.
3. Adaptar para um comando `TX` ou para o lado Android (`int[] patternMicros`).

---

## 7. Setup e loop principal

```cpp
void setup() {
  UART.begin(BAUD);
  if (!display.begin(SSD1306_SWITCHCAPVCC, OLED_ADDR)) {
    UART.println(F("[WARN] SSD1306 nao inicializou. Seguindo sem display."));
  } else {
    show3("IR ASCII v1.0", "Aguardando cmd", "");
  }
  IrSender.begin(IR_SEND_PIN, ENABLE_LED_FEEDBACK, USE_DEFAULT_FEEDBACK_LED_PIN);
  IrReceiver.begin(IR_RECV_PIN, ENABLE_LED_FEEDBACK, USE_DEFAULT_FEEDBACK_LED_PIN);
  UART.println(F("[IR] pronto. Digite HELP."));
}
```

- Inicializa:
  - UART (console).
  - Display SSD1306 (se falhar, segue apenas via serial).
  - `IrSender` e `IrReceiver` nos pinos configurados.
- Mostra splash “IR ASCII v1.0”.

```cpp
void loop() {
  doREC();
  while (UART.available()) {
    ...
    if (c == '
') {
      asciiBuf[...] = 0;
      handleAsciiLine(asciiBuf);
      asciiLen = 0;
    } else {
      asciiBuf[asciiLen++] = (char)c;
    }
  }
}
```

- `doREC()` monitora continuamente o receptor IR.
- A leitura da UART acumula a linha e, quando encontra `
`, chama `handleAsciiLine()` para executar o comando.

---

## 8. Fluxo de uso

1. Conectar o ESP32 ao PC (USB) e alimentar a fonte de 5 V externa do LED IR.
2. Abrir o monitor serial em **115200 bps**.
3. Verificar a mensagem:

   ```text
   [IR] pronto. Digite HELP.
   ```

4. Opcional: confirmar no OLED o splash `IR ASCII v1.0`.
5. Usar comandos:
   - `HELP`
   - `NEC 20DF10EF`
   - `TX 38000 9000,4500,560,560,560,560`
   - `RAW 10 20 30`
   - Pressionar um controle remoto na frente do receptor e depois usar `LAST_RECV` para ver o padrão capturado.

---

## 9. Notas finais

- Ajuste o valor dos resistores conforme o LED IR e a corrente desejada (para correntes altas, considere MOSFET lógico).
- Teste a emissão de IR com a câmera do celular (a maioria enxerga o brilho IR).
- O console ASCII foi desenhado para ser didático e fácil de mapear para a API do Android (`ConsumerIrManager`), facilitando a criação de uma ponte entre o AOSP e o hardware externo via ESP32.

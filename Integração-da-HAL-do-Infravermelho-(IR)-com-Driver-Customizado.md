# Integração da HAL do Infravermelho (IR) com Driver Customizado

## Objetivo

O foco da HAL (Hardware Abstraction Layer) é integrar o **driver customizado** criado para envio de comandos no formato:

```
TX <frequência> <vetor_de_pulsos>
```

O propósito é permitir que o sistema Android utilize o driver customizado via HAL para transmitir sinais infravermelhos (IR) diretamente a partir de aplicativos de usuário.

---

## Pesquisa Inicial

A primeira etapa foi compreender como a **HAL padrão do Android** para IR funciona.
Foi realizada uma busca no **Android Code Search** utilizando os termos `"ir"` e `"consumerir"`, resultando em referências à interface AIDL do IR:

🔗 [[android/hardware/ir/aidl/android/hardware/ir/](https://cs.android.com/android/platform/superproject/+/android-latest-release:hardware/interfaces/ir/aidl/android/hardware/ir/)](https://cs.android.com/android/platform/superproject/+/android-latest-release:hardware/interfaces/ir/aidl/android/hardware/ir/)

Essa interface define:

* Faixa de frequência mínima e máxima suportada;
* Função principal `transmit()` responsável pelo envio do sinal IR.

---

## Estrutura Encontrada

Durante a análise do repositório, foram localizados dois diretórios principais da HAL:

* **1.0** → versão antiga, baseada em HIDL
* **AIDL** → versão moderna, utilizada nas versões recentes do AOSP (a escolhida neste projeto)

Na pasta `hardware/interfaces/ir/aidl/default`, foram encontrados exemplos de implementação da HAL (`main.cpp`, `ConsumerIr.cpp`, etc.), que servem apenas como referência e não acessam o hardware real.

---

## Primeiro Obstáculo

No início, não sabíamos que a HAL já fazia parte do AOSP.
A equipe tentou **copiar manualmente os arquivos da HAL** para dentro do `device/`, o que causou **erros de compilação** e atrasos (mais de uma semana de tentativas).

Após suporte de **Mateus Preste (obrigado, Preste)**, entendemos que o caminho correto era **chamar a HAL padrão já existente** diretamente no `.mk` do dispositivo, sem duplicá-la.

---

## O Caminho Correto

1. **Localização da HAL existente**

   ```
   hardware/interfaces/ir/aidl/default/
   ```

2. **Ativação da HAL no produto**
   No arquivo `.mk` do device, adicionamos:

   ```makefile
   PRODUCT_PACKAGES += \
       android.hardware.ir-service.example
   ```

3. **Compilação e Verificação**

   Após compilar o AOSP, abrimos o emulador e executamos:

   ```bash
   adb shell service list | grep ir
   ```

   Resultado esperado:

   ```
   android.hardware.ir.IConsumerIr/default: [android.hardware.ir.IConsumerIr]
   ```

   Isso confirma que a HAL foi carregada com sucesso.

---

## Modificação do `main.cpp`

A HAL padrão ainda estava no modo de exemplo (`CLI mode`), apenas simulando transmissões.
O próximo passo foi adaptar o `main.cpp` para usar o **driver real via SYSFS**.

### Principais Funções:

* **`transmit()`**
  Recebe `frequency` e `pattern` (vetor de pulsos) e envia para o arquivo do driver:

  ```bash
  /sys/kernel/infrared/transmit
  ```

  Exemplo de escrita:

  ```cpp
  WriteStringToFile("TX 38000 560 1690 560 560 ...", "/sys/kernel/infrared/transmit");
  ```

* **`getCarrierFrequencies()`**
  Retorna a faixa suportada, exemplo:

  ```cpp
  {{30000, 60000}}
  ```

* **Registro da HAL**
  O `main.cpp` instancia o serviço `IConsumerIr/default` e o registra no binder do Android:

  ```cpp
  AServiceManager_addService(ir->asBinder().get(), "android.hardware.ir.IConsumerIr/default");
  ```

---

## Permissões SEPolicy

Para permitir que a HAL acesse o driver via `/sys`, foi criado o arquivo:

```
device/devtitans/kraken/sepolicy/ir.te
```

Conteúdo:

```te
allow hal_ir_default sysfs:file { getattr open read write };
```

Em seguida, adicionamos a política no `.mk` do produto:

```makefile
BOARD_SEPOLICY_DIRS += device/devtitans/kraken/sepolicy
```

---

## Expondo a Feature ao Framework

Para o Android reconhecer que o dispositivo possui hardware IR e permitir que aplicativos usem a API `ConsumerIrManager`, adicionamos no `.mk`:

```makefile
PRODUCT_COPY_FILES += \
    frameworks/native/data/etc/android.hardware.consumerir.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.hardware.consumerir.xml
```

Isso ativa a constante:

```java
PackageManager.FEATURE_CONSUMER_IR
```

---

## Testes e Resultados

Após recompilar o AOSP e emular novamente, verificamos nos logs (`adb logcat | grep ir-service`) o funcionamento da HAL:

```
I android.hardware.ir-service.example: IR transmit: freq=38000 Hz, len=1 (mode=sysfs)
I android.hardware.ir-service.example: IR transmit (SYSFS) enviado -> /sys/kernel/infrared/transmit :: 38000 1
```

O driver recebeu corretamente o comando via `sysfs`, confirmando a integração HAL ↔ driver.

---

## Conclusão

A integração foi bem-sucedida ao:

* Reutilizar a HAL AIDL do Android;
* Adaptar o `main.cpp` para o modo SYSFS (driver real);
* Configurar permissões SEPolicy adequadas;
* Expor a feature `FEATURE_CONSUMER_IR` ao framework;
* Confirmar funcionamento via logs e testes práticos.

Os testes finais e o uso da HAL integrada no aplicativo Android serão apresentados na seção **Aplicativo**.

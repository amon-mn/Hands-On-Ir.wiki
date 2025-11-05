<html><head></head><body><h1>Aplicativo Android para Emissão Infravermelha</h1>
<h2>Objetivo</h2>
<p>Desenvolver aplicativos Android capazes de <strong>interagir com a HAL do Infravermelho (IR)</strong> e <strong>testar o driver customizado</strong>, permitindo o envio de sinais IR reais para dispositivos externos (como projetores, TVs e aparelhos de ar-condicionado).</p>
<p>Foram criadas <strong>duas versões principais</strong> do aplicativo:</p>
<ol>
<li>
<p><strong>App de Teste (IrHalApp)</strong> – voltado à validação técnica da HAL e do driver.</p>
</li>
<li>
<p><strong>App Final (IrRemote)</strong> – com interface aprimorada e suporte a múltiplos dispositivos.</p>
</li>
</ol>
<hr>
<h2>1. App de Teste — <em>IrHalApp</em></h2>
<p>O <strong>IrHalApp</strong> foi o primeiro aplicativo desenvolvido para validar o funcionamento completo da pilha Android → HAL → Driver → Firmware ESP32.</p>
<h3>📲 Funcionalidades</h3>
<ul>
<li>
<p>Verifica se o emissor IR está disponível (<code inline="">hasIrEmitter()</code>).</p>
</li>
<li>
<p>Exibe as faixas de frequência suportadas pela HAL (<code inline="">getCarrierFrequencies()</code>).</p>
</li>
<li>
<p>Envia sinais IR com frequência e padrões definidos pelo usuário (<code inline="">transmit()</code>).</p>
</li>
</ul>
<h3>🧱 Estrutura</h3>
<ul>
<li>
<p>Linguagem: <strong>Java</strong></p>
</li>
<li>
<p>API: <strong>ConsumerIrManager</strong></p>
</li>
<li>
<p>SDK: <strong>compileSdk 36 / minSdk 28</strong></p>
</li>
<li>
<p>Permissões utilizadas:</p>
</li>
</ul>
<pre><code class="language-xml">&lt;uses-feature android:name="android.hardware.consumerir" android:required="true" /&gt;
&lt;uses-permission android:name="android.permission.TRANSMIT_IR" /&gt;
</code></pre>
<h3>🖼️ Interface</h3>
<p>A interface contém:</p>
<ul>
<li>
<p>Campos para inserir <strong>frequência (Hz)</strong> e <strong>vetor de pulsos (μs)</strong>;</p>
</li>
<li>
<p>Botões para:</p>
<ul>
<li>
<p>“Checar IR” — verifica se o hardware está disponível;</p>
</li>
<li>
<p>“Faixas” — lista frequências suportadas pela HAL;</p>
</li>
<li>
<p>“Transmitir” — envia o padrão IR informado.</p>
</li>
</ul>
</li>
</ul>
<p>Exemplo de transmissão:</p>
<pre><code>Frequência: 38000
Padrão: 9000,4500,560,560,560,560,560,1690,560,560
</code></pre>
<p>Resultado no log do app:</p>
<pre><code>transmit(freq=38000, len=10) enviado.
</code></pre>
<p>O código completo inclui <code inline="">MainActivity.java</code>, <code inline="">activity_main.xml</code>, <code inline="">AndroidManifest.xml</code> e <code inline="">build.gradle</code>, conforme descrito na documentação técnica.</p>
<hr>
<h2>2. App Final — <em>IrRemote</em></h2>
<p>Após validar o funcionamento da HAL, foi desenvolvido o <strong>aplicativo final</strong>, com foco em <strong>usabilidade e controle de múltiplos dispositivos</strong>.</p>
<h3>🎨 Interface</h3>
<p>O app foi desenvolvido com <strong>design customizado</strong>, permitindo que o usuário:</p>
<ul>
<li>
<p>visualize o <strong>status da conexão IR</strong> (“Emissor IR Conectado”);</p>
</li>
<li>
<p>cadastre <strong>dispositivos eletrônicos</strong> (ex: <em>DataShow</em>, <em>TV IR</em>, <em>SmartLamp</em>, <em>Ar-Condicionado Split</em>);</p>
</li>
<li>
<p>adicione <strong>novos comandos IR</strong> informando nome, frequência e padrão;</p>
</li>
<li>
<p>execute transmissões por meio de <strong>botões individuais</strong>.</p>
</li>
</ul>
<p>Exemplo prático:<br>
No dispositivo <strong>DataShow</strong>, foram implementados comandos reais:</p>
<pre><code>Freeze, Menu, Mute, Power, Seta para Direita/Esquerda/Cima/Baixo, Ok
</code></pre>
<p>Esses comandos utilizam a biblioteca <code inline="">ConsumerIrManager</code> para enviar sinais diretamente à HAL, que repassa ao driver e ao firmware.</p>
<hr>
<h2>⚙️ Tecnologias e Integração</h2>

Camada | Função | Interface
-- | -- | --
Aplicativo Android | Envia comandos via ConsumerIrManager | API pública Android
HAL AIDL | Recebe e encaminha comandos transmit() | /sys/kernel/infrared/transmit
Driver Customizado | Repassa comandos via USB para ESP32 | Módulo de kernel (ir_emitter.c)
Firmware ESP32 | Emite o sinal físico via LED IR | IRsend.sendRaw()


<p>Fluxo de comunicação:</p>
<pre><code>App → HAL → Driver → Firmware (ESP32) → LED IR
</code></pre>
<hr>
<h2>🧬 Resultados e Melhorias Futuras</h2>
<p>✅ <strong>Concluído:</strong></p>
<ul>
<li>
<p>Aplicativo funcional e integrado com HAL real;</p>
</li>
<li>
<p>Suporte completo ao envio de comandos IR;</p>
</li>
<li>
<p>Interface intuitiva e responsiva.</p>
</li>
</ul>
<p>⚠️ <strong>Pendências e melhorias:</strong></p>
<ul>
<li>
<p>Permitir ao usuário <strong>cadastrar novos dispositivos</strong> diretamente pela interface;</p>
</li>
<li>
<p>Implementar <strong>edição e exclusão</strong> de comandos;</p>
</li>
<li>
<p>Corrigir pequenos bugs de layout e validação;</p>
</li>
<li>
<p>Unificar lógica de cadastro local com armazenamento persistente.</p>
</li>
</ul>
<hr>
<h2>📘 Conclusão</h2>
<p>A etapa de desenvolvimento dos aplicativos consolidou toda a integração da pilha de software:</p>
<p><strong>Android App → HAL → Driver → Firmware → Hardware (LED IR)</strong></p>
<p>O <strong>IrHalApp</strong> foi essencial para validar a comunicação técnica, enquanto o <strong>IrRemote</strong> representou a transição para um produto final utilizável, capaz de controlar dispositivos reais por infravermelho, com base na arquitetura completa desenvolvida pelo projeto.</p></body></html>
<h2>Objetivo</h2>
<p>Desenvolver um aplicativo Android capazes de <strong>interagir com a HAL do Infravermelho (IR)</strong> e <strong>testar o driver customizado</strong>, permitindo o envio de sinais IR reais para dispositivos externos (como projetores, TVs e aparelhos de ar-condicionado).</p>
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
<h3>Funcionalidades</h3>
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
<h3>Estrutura</h3>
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
<h3>Interface</h3>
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
<p>Após a validação da HAL, o desenvolvimento do aplicativo final focou na <strong>usabilidade</strong>, no <strong>gerenciamento dinâmico</strong> e, principalmente, na capacidade de <strong>aprender novos sinais (IR Learning)</strong> diretamente do hardware.</p>

<h3>Interface e Experiência do Usuário (UX)</h3>
<p>O app foi projetado com uma interface moderna e responsiva, oferecendo as seguintes funcionalidades:</p>
<ul>
    <li>
        <p><strong>Monitoramento de Status:</strong> Visualização em tempo real da conexão com o Emissor IR (Card de Status no topo).</p>
    </li>
    <li>
        <p><strong>Gerenciamento de Dispositivos (CRUD Completo):</strong> Visualização em grid, criação via botão flutuante (+) e opções de <strong>Editar/Excluir</strong> via clique longo nos cards.</p>
    </li>
    <li>
        <p><strong>Gerenciamento de Comandos:</strong> Listar, testar (enviar), editar e excluir comandos individuais dentro de cada dispositivo.</p>
    </li>
    <li>
        <p><strong>Aprendizado de Sinais:</strong> Modo de aprendizado via FAB que exibe um <em>loading</em> ("Lendo sinal IR..."), aguarda o hardware capturar o sinal físico e preenche automaticamente o formulário.</p>
    </li>
</ul>

<h3>Arquitetura Técnica e Integração</h3>
<p>O grande diferencial técnico desta versão é a capacidade de comunicar com APIs ocultas (<code>@hide</code>) do Framework Android para realizar a recepção de sinais.</p>

<h4>Desafio Técnico: Acesso a APIs Ocultas</h4>
<p>Para contornar a limitação do SDK oficial sem modificá-lo, utilizamos uma arquitetura baseada em <strong>Java Reflection</strong> e <strong>Dynamic Proxy</strong>:</p>
<ul>
    <li>
        <p><strong>Reflection:</strong> Utilizado para invocar o método oculto <code>startLearning</code> do <code>ConsumerIrManager</code>.</p>
    </li>
    <li>
        <p><strong>Dynamic Proxy:</strong> Utilizado para criar, em tempo de execução, uma implementação da interface de callback do sistema (<code>LearnCallback</code>).</p>
    </li>
</ul>

<h4>Estrutura de Classes (Pacote <code>util</code>)</h4>
<p>Para manter a arquitetura limpa (<em>Clean Architecture</em>), a lógica complexa foi isolada:</p>
<ul>
    <li><p><strong><code>IrReflectionUtil</code>:</strong> Encapsula a complexidade do Reflection e Proxy.</p></li>
    <li><p><strong><code>IrLearningListener</code>:</strong> Interface de callback limpa para a UI.</p></li>
    <li><p><strong><code>IrSignal</code>:</strong> DTO (Data Transfer Object) que transporta frequência e padrão de forma segura.</p></li>
</ul>

<h4>Fluxo de Dados (Recebimento/Learning):</h4>
<pre><code>1. UI: Usuário clica em "Aprender"
2. App (Reflection): Invoca startLearning no Framework e passa um Proxy
3. Framework/HAL: Envia comando ao Driver e aguarda
4. Driver: Escreve LAST_RECV no sysfs e faz polling filtrando a resposta
5. Retorno: Driver devolve dados limpos → HAL processa → App recebe callback
6. UI: Formulário é preenchido automaticamente
</code></pre>

<hr>

<h2>Resumo da Integração</h2>

<table border="1" style="border-collapse: collapse; width: 100%;">
    <thead>
        <tr>
            <th>Camada</th>
            <th>Função no TX (Envio)</th>
            <th>Função no RX (Aprendizado)</th>
            <th>Interface</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>App Android</strong></td>
            <td>Chama <code>irManager.transmit()</code></td>
            <td>Chama <code>startLearning()</code> via <strong>Reflection</strong></td>
            <td><code>ConsumerIrManager</code></td>
        </tr>
        <tr>
            <td><strong>Framework</strong></td>
            <td>Repassa para o Serviço</td>
            <td>Gerencia Callback e Threading</td>
            <td><code>IConsumerIrService</code></td>
        </tr>
        <tr>
            <td><strong>HAL (AIDL)</strong></td>
            <td>Formata e escreve no Sysfs</td>
            <td>Escreve gatilho e lê resposta</td>
            <td><code>/sys/kernel/infrared/*</code></td>
        </tr>
        <tr>
            <td><strong>Driver</strong></td>
            <td>Envia <code>TX ...</code> via USB</td>
            <td>Envia <code>LAST_RECV</code>, filtra logs e retorna</td>
            <td>Módulo <code>ir_remote.ko</code></td>
        </tr>
        <tr>
            <td><strong>Firmware</strong></td>
            <td>Aciona LED IR</td>
            <td>Captura sensor e imprime na Serial</td>
            <td>ESP32 / Arduino</td>
        </tr>
    </tbody>
</table>

<hr>

<h2>Resultados Alcançados</h2>
<p>Diferente da versão inicial, o <strong>IrRemote</strong> agora é uma solução completa de controle universal:</p>
<ul>
    <li>
        <p>✅ <strong>Integração Total:</strong> Comunicação bidirecional (Envio e Recebimento) funcionando.</p>
    </li>
    <li>
        <p>✅ <strong>Robustez:</strong> Tratamento de erros (Timeouts, Hardware desconectado) e concorrência (Threads de background).</p>
    </li>
    <li>
        <p>✅ <strong>Persistência:</strong> Banco de dados local (Room/SQLite) para salvar dispositivos e comandos aprendidos.</p>
    </li>
    <li>
        <p>✅ <strong>Usabilidade:</strong> Fluxo intuitivo com Dialogs, Loadings e Feedback visual (Toasts).</p>
    </li>
</ul>

<hr>

<h2>Conclusão</h2>
<p>A etapa de desenvolvimento dos aplicativos consolidou toda a integração da pilha de software:</p>
<p><strong>Android App → Framework → HAL → Driver → Firmware → Hardware</strong></p>
<p>O projeto evoluiu de uma prova de conceito de envio de sinais para um <strong>Clonador de Controles Remotos</strong> funcional, demonstrando domínio sobre toda a pilha do Android, do Kernel à Interface do Usuário.</p>
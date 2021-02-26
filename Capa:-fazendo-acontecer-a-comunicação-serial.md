## Dos fundamentos teóricos até a indispensável prática.
***

A ideia é tratar sobre os protocolos de comunicações do Arduino (para os puritas, dos microcontroladores embarcados na plataforma Arduino), tanto abordando os fundamentos teóricos quanto trazendo de arrasto a indispensável prática. Tá legal, mais um conteúdo sobre **protocolo de comunicação serial** em que um Arduino "fala" (:man_facepalming:) com outro microcontrolador ou dispositivo. Sim e não! Vamos discorrer sobre os protocolos \[UART, SPI, I2C/TWI, CANbus, Modbus Serial (RS232, RS422 e RS485) e Modbus TCP/IP\] e outros correlatos. No entanto, o diferencial desta abordagem, ao longo de ?????5 (cinco) capítulos?????, será explorar o emprego de registradores compartilhados (porta com o mundo externo) e demonstrar o funcionamento na bancada de testes; de modo a contribuir para o constante progresso dos makers, numa empreitada focando especificidades das redes de automação industriais.

> 👍 **Siga o roteiro**: leia primeiro todo capítulo, depois mergulhe fundo navegando pelos _links_.

A **finalidade do trabalho** é produzir um material para auto aprendizado, sendo fruto da coleta de informações e colaborações disponíveis em manuais, artigos e fóruns sobre o assunto. Toda e qualquer citação a produto comercial é pura amostragem do mercado, não representando qualquer vínculo, indicação ou retorno financeiro; aliás, preferencialmente, o foco se voltará a soluções que adotem a filosofia _open-source_.
***
Vamos começar dessecando a terminologia **protocolo de comunicação serial** em três partes. Comunicação é por consenso conhecida como a troca de informação entre dois ou mais interlocutores. Em sistemas embarcados, a comunicação significa a troca de dados, num arranjo de bits, entre microcontroladores. Esta troca de bits de dados entre _µC_ é feita respeitando alguma regra previamente definida, tratando-se do protocolo de comunicação. Agora, caso o dado seja enviado de forma serial; isto é, em "fila indiana" (um bit atrás do outro) tem-se um protocolo de comunicação serial. 

Temos que dedicar algumas linhas ao contraponto da comunicação serial: protocolo de comunicação paralela. Por dedução natural, neste protocolo uma carreira de bits é transmitida simultaneamente, exigindo um barramento com múltiplos fios. Enquadram-se como protocolos de comunicação paralela: ISA, ATA, SCSI, PCI e IEEE-48.   

Aproveitando a temática protocolos, lanço as seguintes questões: nos µCs, onde se encontram os protocolos de comunicações? Sim, reforço a pergunta: onde ficam as regras que estabelecem o modo como se efetuará a troca de dados, seja entre microcontroladores ou dispositivos (sensores e atuadores)?

Como estamos falando de Arduino, as respostas se encontram nos links a seguir, que apontam para as _libraries_: [UART](https://www.arduino.cc/search?tab=reference&q=uart), [SPI](https://www.arduino.cc/search?tab=reference&q=spi), [I2C/TWI](https://www.arduino.cc/search?q=i2c&tab=reference), [CAN bus](https://www.arduino.cc/search?q=can&tab=reference), [Modbus](https://www.arduino.cc/search?q=modbus&tab=reference), [Ethernet](https://www.arduino.cc/search?q=ethernet&tab=reference). Certamente, iremos nos valer das mesmas, diante da alternativa mais penosa de recriarmos a roda com a unha.

Os protocolos são como uma linguagem comum que o sistema utiliza para entender os dados.

Nos capítulos subsequentes, vamos lidar individualmente com os diversos protocolos de comunicação serial, cada qual com suas características próprias que promovem prós e contras para efetivar a interligação. Os protocolos de comunicações alvos de estudo não se prestam somente para interligar µCs, apesar de ser este o nosso foco. Muitos dispositivos sensores e atuadores e, também, _shields_ (acessórios periféricos: cartão SD, receptor GPS, placas ethermet, etc) utilizam-se destes protocolos para transferir dados com o microcontrolador, suplantando algumas limitações do simples emprego das GPIO (portas de entrada/saída de propósito geral).

<<<<<<Foto de sensores>>>>>>>>

### Conceitos básicos

Já sabemos que a comunicação serial se realiza de modo sequencial, bit a bit, formando um trem de pulsos binários, representados por 0 (LOW) e 1 (HIGH). No entanto, para que a comunicação se estabeleça alguns critérios básicos devem ser pré-definidos: (i) modo de transmissão (simplex, half-duplex ou duplex); (ii) sincronismo (síncrono ou assíncrono); (iii) parâmetros de transmissão (baudrate, framing, bits start/stop, controle de erro); (iv) endereçamento (remetente e destinatário).

**Modo Simplex:** no modo simplex, qualquer meio, ou seja, o remetente ou o receptor, pode estar ativo ao mesmo tempo. Portanto, se o remetente está transmitindo os dados, o receptor só pode aceitar e vice-versa. Portanto, o método simplex é uma técnica de comunicação unilateral. Os exemplos bem conhecidos de método simplex são Televisão e Rádio.

**Modo Half Duplex:** no método half duplex, tanto o remetente quanto o receptor podem estar ativos, mas não ao mesmo tempo. Portanto, se o remetente está transmitindo, o receptor pode aceitar, mas não pode enviar, e vice-versa. O exemplo mais conhecido de half duplex é a internet, onde o usuário envia uma solicitação de dados e os obtém do servidor.

**Modo Full Duplex:** no modo full duplex, o receptor e o transmissor podem enviar dados um ao outro ao mesmo tempo. O exemplo conhecido é o telefone celular.

**Comunicação Síncrona:** utiliza-se de uma sinalização externa (fio de clock) que estabelece o relógio (sincronismo) entre transmissor e receptor.

**Comunicação Assíncrona:** NÃO utiliza, veja bem, clock externo; o que potencializa a importância das flags start/stop para que o receptor "ajuste" o relógio interno.

**Baud Rate:** a taxa de transmissão é a taxa na qual os dados são transferidos entre o transmissor e o receptor na forma de bits por segundo (bps). A "cadência" mais comumente usada é de 9600 bps. Mas há outras opções de taxas, tais como: 1200, 2400, 4800, 57600, 115200. Quanto maior a baud rate, mais dados serão transferidos por vez. Além disso, para a comunicação de dados, a taxa de transmissão deve ser a mesma para o transmissor e o receptor.

**Framing:** o enquadramento refere-se ao número de bits de dados a serem enviados do transmissor para o receptor. O número de bits de dados difere conforme o caso de aplicação. A maior parte do aplicativo usa 8 bits como bits de dados padrão, mas também pode ser selecionado como 5, 6 ou 7 bits.

**Flags Start/Stop:** as "bandeirolas" de sincronização são importantes para selecionar um bloco de dados. Ele informa o início e o fim dos bits de dados. O transmissor definirá os bits de início e de parada para o quadro de dados e o receptor irá identificá-los e realizar correspondente processamento.

**Controle de erros:** o controle de erros desempenha um papel importante durante a comunicação serial, pois existem muitos fatores que afetam e adicionam ruído na comunicação serial. Para se livrar desse erro, os bits de paridade são usados ​​para verificar a paridade par ou ímpar. Portanto, se o quadro de dados contém o número par de 1s, ele é conhecido como paridade par e o bit de paridade no registro é definido como 1. Da mesma forma, se o quadro de dados contém o número ímpar de 1s, ele é conhecido como paridade ímpar e limpa o bit de paridade ímpar no registro.

**Endereçamento:** bem, se o propósito é interligar A e B, é fundamental que os mesmos sejam identificados por meio de algum processo de endereçamento, geralmente efetuado pela designação de um ID (número de identificação) do dispositivo. 

***
### Fazendo acontecer a comunicação serial

**Nível Iniciante**
- Capítulo 1: Isolado numa ilha
- Capítulo 2: Protocolos: UART, SPI, I2C/TWI e CANbus
- Capítulo 3: Modbus Serial e Modbus Ethernet

**Nível Avançado**
- Capítulo 4: Gateways e/ou conversores
- Capítulo 5: Integração ao infinito

***



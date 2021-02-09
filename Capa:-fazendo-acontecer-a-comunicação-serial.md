## Dos fundamentos teóricos até a indispensável prática.
***

A ideia é tratar sobre os protocolos de comunicações do Arduino, tanto abordando os fundamentos teóricos quanto trazendo de arrasto a indispensável prática. Tá legal, mais um conteúdo sobre **protocolo de comunicação serial** em que um Arduino "fala" (:man_facepalming:) com outro microcontrolador ou dispositivo. Sim e não! Vamos discorrer sobre os protocolos \[UART, SPI, I2C, CANbus, Modbus Serial (RS232, RS422 e RS485) e Modbus TCP/IP\] e outros correlatos. No entanto, o diferencial desta abordagem, ao longo de ?????5 (cinco) capítulos?????, será explicar a razão do emprego dos registradores (variáveis em arrays) e demonstrar o funcionamento na bancada de testes; de modo a contribuir para o constante progresso dos makers rumo ao mundo das redes de automação industriais.

> 👍 **Siga o roteiro**: leia primeiro todo capítulo, depois mergulhe fundo navegando pelos _links_.

A **finalidade do trabalho** é produzir um material para auto aprendizado, sendo fruto da coleta de informações e colaborações disponíveis em manuais, artigos e fóruns sobre o assunto. Toda e qualquer citação a produto comercial é pura amostragem do mercado, não representando qualquer vínculo, indicação ou retorno financeiro; aliás, preferencialmente, o foco se voltará a soluções que adotem a filosofia _open-source_.
***
Vamos começar dessecando a terminologia **protocolo de comunicação serial** em três partes. Comunicação é por consenso conhecida como a troca de informação entre dois ou mais interlocutores. Em sistemas embarcados, a comunicação significa a troca de dados, num arranjo de bits, entre microcontroladores. Esta troca de bits de dados entre _µC_ é feita respeitando alguma regra previamente definida, tratando-se do protocolo de comunicação. Agora, caso o dado seja enviado de forma serial; isto é, em "fila indiana" (um bit atrás do outro) tem-se um protocolo de comunicação serial. 

Temos que dedicar algumas linhas ao contraponto da comunicação serial: protocolo de comunicação paralela. Por dedução natural, neste protocolo uma carreira de bits é transmitida simultaneamente, exigindo um barramento com múltiplos fios. Enquadram-se como protocolos de comunicação paralela: ISA, ATA, SCSI, PCI e IEEE-48.   

Aproveitando a temática protocolos, lanço as seguintes questões: nos µCs, onde se encontram os protocolos de comunicações? Sim, reforço a pergunta: onde ficam as regras que estabelecem o modo como se efetuará a troca de dados, seja entre microcontroladores ou dispositivos (sensores e atuadores)?

Como estamos falando de Arduino, as respostas se encontram nos links a seguir, que apontam para as _libraries_: [UART](https://www.arduino.cc/search?tab=reference&q=uart), [SPI](https://www.arduino.cc/search?tab=reference&q=spi), [I2C](https://www.arduino.cc/search?q=i2c&tab=reference), [CAN bus](https://www.arduino.cc/search?q=can&tab=reference), [Modbus](https://www.arduino.cc/search?q=modbus&tab=reference), [Ethernet](https://www.arduino.cc/search?q=ethernet&tab=reference). Certamente, iremos nos valer das mesmas, diante da alternativa mais penosa de recriarmos a roda com a unha.

Nos capítulos subsequentes, vamos lidar individualmente com os diversos protocolos de comunicação serial, cada qual com suas características próprias que promovem prós e contras para efetivar a interligação.  

***
**Fazendo acontecer a comunicação serial**

**Nível Iniciante**
- Capítulo 1: Isolado numa ilha
- Capítulo 2: Protocolos: UART, SPI, I2C e CANbus
- Capítulo 3: Modbus Serial e Modbus Ethernet

**Nível Avançado**
- Capítulo 4: Gateways e/ou conversores
- Capítulo 5: Integração ao infinito

***



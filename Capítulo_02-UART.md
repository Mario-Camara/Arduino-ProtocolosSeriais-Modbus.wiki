***
# 1. INTRODUÇÃO

> Aqui **estamos todos conectados** para sairmos melhores e mais fortes.

Vou começar este capítulo fazendo justiça  (🤦‍♂️) ao capítulo anterior. Mesmo no capítulo de introdução, que tinha por finalidade desenvolver _sketchs_ isolados, sem  interação com o mundo externo; se liga, houve conexão SIM: entre o Arduino e o PC (IDE Arduino) para carregar o programa. E, surpresa, a comunicação se deu por UART (Universal Asynchrounous Receiver/Transmiter ou Receptor/Transmissor Universal Assíncrono) que se utilizou da ligação USB. Adiante utilizaremos bastante os pinos 0->TX e 1<-RX para estabelecer a comunicação serial; no entanto, é bom saber que há uma concorrência (multiplexação do canal) para emprego da USB.  

***
## 1.1. OBJETIVOS
- No primeiro capítulo preparamos uma _protoboard_ de teste (Arduino UNO "escravo").
- Utilizando-nos da canalização serial - **UART** - entre dois Arduinos, vamos **supervisionar (monitorar[R] e controlar[RW]) os valores dos registradores do escravo**: 
  - [RW] Coils (bit);
  -  [R] Discrete Inputs (bit);
  -  [R] Input Registers (palavra de 16 bits); e
  - [RW] Holding Registers (palavra de 16 bits). 

***
## 1.2. CARACTERÍSTICAS

Estamos desenvolvendo nosso trabalho sobre a placa Arduino UNO; assim sendo, dispomos dos pinos (RX<-0) e o pino (TX->1) que, prioritariamente,  devem ser os designados para efetivar a comunicação serial UART. É interessante saber que o Arduino possui esta funcionalidade de forma nativa, dispondo de hardware (seja chip FTDI - FT232, Mega 8U2 ou 16U2) e software (biblioteca que se carrega automaticamente) dedicados para executar a tarefa de comunicação serial. Portanto, não se faz necessário declarar uma biblioteca específica, a não ser que se precise utilizar um maior número de canais seriais. 

Caso seja necessário implementar maior número de canais de comunicação serial, recorra a biblioteca [<SoftwareSerial.h>](https://www.arduino.cc/en/Reference/SoftwareSerial); é claro, não será alcançado o patamar máximo de baud rate, tal como pela serial por hardware. Um ponto interessante, o hardware UART pode estar (i) built-in num único uC; (ii) on-board - caso da placa Arduino UNO; ou (iii) off-board.  Verifique as especificidades de sua placa, pois [conforme o modelo](https://www.arduino.cc/reference/en/language/functions/communication/serial/) pode ser que disponha de múltiplos canais seriais nativas.  

Agora, preciso que você esteja alerta. Conforme sua necessidade, não se trata somente da biblioteca. Precisamos entender um pouco sobre os níveis lógico - tensão elétrica de operação das portas, estamos falando praticamente de camada física. As portas dos microcontroladores trabalham com padrão TTL (nível lógico 3,3 ou 5 volts), enquanto os computadores trabalham utilizando o padrão RS-232 (± 12 V com lógica invertida). Um adendo, o pessoal da velha guarda, não espere encontrar os conectores DB9 e DB25, pois estes já se aposentaram. 

//////////////imagem de níveis lógicos UART e RS-232////////////////////

Portanto, caso precise interligar dois Arduinos UNO, está tudo bem! Já se o propósito for interligar o Arduino a porta serial de um PC, um CLP (Controlador Lógico Programável) ou outro equipamento (veja o respectivo manual), será necessário interpor um adaptador (TTL <-> RS-232, RS-422, RS-485 ou USB). Que tal colocar neste contexto a fibra ótica? É boa a hora de separar o joio do trigo: uma coisa são os adaptadores para ajustar níveis lógicos (padrão de camada física: TTL, RS-232, RS-422, RS-485 ou FO); outra coisa são os inúmeros protocolos de comunicações (UART, CAN, Modbus, NMEA, SATA), que nos fazem, por vezes, recorrer aos conversores. Fique ligado, é muito comum se confundir.

//////////////imagem de adaptadores////////////////////

Abordaremos os parâmetros de configuração do protocolo. Conforme revela a sigla UART (Universal Asynchrounous Receiver/Transmiter) estamos lidando com um protocolo assíncrono. Assim sendo, temos que atentar MUITO aos seguintes parâmetros, de ambos os lados:   
- Baud Rate: 1.200, 2.400, 4.800, 9.600 (padrão), 19.200, 38.400, 57.600 ou 115.200 (bps ou bauds)
- Flag (ou bit) START: "0" - LOW 
- Data lenght:  (usual, iniciar a transmissão com o dígito menos significativo - LSB)
- Parity: none, even or odd
- Flag STOP: "1" - HIGH (1; 1,5 ou 2 bits)
- Endereçamento: por enquanto, já que temos uma comunicação 1:1 (ponto-a-ponto), não será preocupação. Só precisamos "cruzar" RX e TX entre as partes comunicantes. Não cabe nesta modalidade de comunicação - UART - o conceito mestre-escravo.

////////////////////imagem do frame/////////////////////

***
## 1.3. COMENTÁRIOS E RECOMENDAÇÕES
  
Revelarei um segredo, só entre nós (🤦‍♂️): **UART tem mania de tabela ASCII** (_American Standard Code for Information Interchange_). A razão de tal predileção é a legibilidade humana. Diz aí, é mais palatável de ler qual das opções: 
> 1. "Alô!"; 
> 2. "41 6C F4 21" (HEX);
> 3. "65 108 244 33" (DEC); 
> 5. "101 154 364 41" (OCT);
> 6. "01000001 01101100 11110100 00100001" (BIN); ou 
> 7. "QWzDtCE=" (Base64).

Já que a máquina só entende números (0 ou 1) e nós precisamos dos caracteres, foi criada uma tabela de conversão (advinha: ASCII), numerada com 255 posições e se distribuiu neste range os caracteres alfabéticos, numéricos e especiais (!@#$%...). Por obra do acaso, o número "7" (meu número da sorte) caiu na posição ASCII("7") = 55 (DEC) ou, caso queira indexar a tabela em hexadecimal, ASCII("7") = 37 (HEX). Brinque de fazer [conversão na tabela ASCII](https://www.rapidtables.com/convert/number/ascii-hex-bin-dec-converter.html) ou coloque o Arduino para trabalhar.  

```
void setup() {
  Serial.begin(9600);
}

void loop() {
   //Serial.println("Tabela ASCII");
  for(int i=0; i<=255; i++){
    Serial.println("|ASCII \tDEC \tHEX \tOCT \tBIN  |");
    Serial.print("|");
    Serial.write(i);
    Serial.print("\t" + String(i) + "\t" + String(i, HEX) + "\t" + String(i, OCT) + "\t" + String(i, BIN) + "\n");
    Serial.println(" -------------------------------------");
    delay(1000);
  }
}

/*... (parte do resultado no monitor serial)
23:01:39.556 ->  -------------------------------------
23:01:40.536 -> |ASCII 	DEC 	HEX 	OCT 	BIN |
23:01:40.583 -> |"7"	55	37	67	110111
23:01:40.583 ->  -------------------------------------
23:01:41.562 -> |ASCII 	DEC 	HEX 	OCT 	BIN |
23:01:41.609 -> |"8"	56	38	70	111000
23:01:41.609 ->  -------------------------------------
23:01:42.584 -> |ASCII 	DEC 	HEX 	OCT 	BIN |
23:01:42.631 -> |"9"	57	39	71	111001
23:01:42.631 ->  -------------------------------------
23:01:43.613 -> |ASCII 	DEC 	HEX 	OCT 	BIN |
23:01:43.659 -> |":"	58	3a	72	111010
23:01:43.659 ->  -------------------------------------
23:01:44.638 -> |ASCII 	DEC 	HEX 	OCT 	BIN |
23:01:44.684 -> |";"	59	3b	73	111011
23:01:44.684 ->  -------------------------------------
...*/
```

Mais ainda, objetivando o posicionamento de texto, a mensagem costuma trazer embutido alguns caracteres de comando que ficam aparentemente invisíveis, tais como: `carriage return (ASCII("\r") = 13` (referente ao índice em decimal);  `newline (ASCII("\n") = 10)`; `horizontal tab (ASCII("\t") = 9)` e outros. Estas marcações de texto (comandos de formatação) e outros comandos diversos, que perfazem um total de 32 posições iniciais da tabela,  fazem muito sentido para ajustar os dados na tela; no entanto, caso a intenção seja a comunicação entre máquinas, temos um fator complicador. Pois então, ao enviar o valor "241<enter>" pelo PuTTY (um programa serial _open source_), grosseiramente, será remetido pela serial: "50 52 49 10".

Tranquilo... há disponível uma função [parseInt()](https://www.arduino.cc/reference/en/language/functions/communication/serial/parseint/) do `objeto Serial` que nos socorrerá nesta questão. Em situações que exijam maior refinamento, tem-se a biblioteca [SerialCommands()](https://www.arduino.cc/reference/en/libraries/serialcommands/). Para virarmos a página, digite num editor de texto qualquer `Alt 241` e me diga (🤦‍♂️), mais ou menos, o que apareceu na tela.
 

***
# 2. DESENVOLVIMENTO

***
## 2.1. HARDWARE NECESSÁRIO

***
## 2.2. SOFTWARE E BIBLIOTECAS

***
## 2.3. CONSIDERAÇÕES DIVERSAS

***
# 3. CONCLUSÃO

A cada capítulo é interessante reforçarmos as características do protocolo estudado em comparação aos demais.  
||**UART**|I2C|SPI|
|---|:---:|---|---|
|Complexidade|**Simples**|Vários dispositivos |Complexo |
|Velocidade|**Lento** |Rápido |Mais rápido |
|Dispositivos|**2 (1:1)** |Até 128 (n:n) |Muitos, mas limitado pelo número de CS (1:n) |
|Número de fios (com GND) |**3 fios (RX, TX)** |3 fios (SCL, SDA) |No mínimo, 5 fios (SCK, MISO, MOSI, CS)|
|Mestre/Escravo |**Não é o caso** |É possível múltiplos mestres/escravos |Único Mestre, possível múltiplos escravos |
|Bibliotecas |**Serial "nativa" ou <SoftwareSerial.h>** |<Wire.h> |<SPI.h> |


***
## 3.1. REFERÊNCIAS 
- Fonte básica de informação: [Arduino Serial](https://www.arduino.cc/reference/en/language/functions/communication/serial/), acessado em 12 de fevereiro de 2021.
- 

***
***
***


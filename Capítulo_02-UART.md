***
# 1. INTRODUÇÃO

> Aqui **estamos todos conectados** para sairmos melhores e mais fortes.

Vou começar este capítulo fazendo justiça  (🤦‍♂️) ao capítulo anterior. Mesmo no capítulo de introdução, que tinha por finalidade desenvolver _sketchs_ isolados, sem  interação com o mundo externo; se liga, houve conexão SIM: entre o Arduino e o PC (IDE Arduino) para carregar o programa. E, surpresa, a comunicação se deu por UART (Universal Asynchrounous Receiver/Transmiter ou Receptor/Transmissor Universal Assíncrono) que serviu de suporte à ligação USB. 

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

Estamos desenvolvendo nosso trabalho sobre a plataforma Arduino UNO; portanto, dispomos dos pinos (RX<-0) e o pino (TX->1) que, prioritariamente,  devem ser os designados para efetivar a comunicação serial. É interessante saber que o Arduino possui esta funcionalidade de forma nativa, dispondo de hardware e software dedicados para executar a tarefa de comunicação serial. Portanto, não se faz necessário carregar uma biblioteca específica, a não ser que se precise utilizar um maior número de canais seriais. 

Caso seja necessário implementar maior número de canais de comunicação serial, recorra a biblioteca [<SoftwareSerial.h>](https://www.arduino.cc/en/Reference/SoftwareSerial); é claro, não será alcançado o patamar máximo de baud rate, tal como pela serial _built-in_. Verifique as especificidades de sua placa, pois [conforme o modelo](https://www.arduino.cc/reference/en/language/functions/communication/serial/) pode ser que disponha de múltiplas portas seriais nativas.  

Agora, preciso que você esteja alerta. Conforme sua necessidade, não se trata somente da biblioteca. Precisamos entender um pouco sobre os níveis de tensão das portas, estamos falando praticamente de camada física. As portas dos microcontroladores trabalham com padrão TTL (3,3 ou 5 V), enquanto os computadores trabalham (a maioria não mais) utilizando o padrão RS232 (± 12 V). Portanto, caso precise interligar dois Arduinos UNO, está tudo bem! Já se o propósito for interligar o Arduino a porta serial de um PC, um CLP (Controlador Lógico Programável) ou outro equipamento (veja o respectivo manual), será necessário interpor um conversor (TTL <-> RS232, RS422, RS485 ou USB).

//////////////imagem de conversores////////////////////

Abordaremos os parâmetros de configuração do protocolo. Conforme revela a sigla UART (Universal Asynchrounous Receiver/Transmiter) estamos lidando com um protocolo assíncrono. Assim sendo, temos que atentar MUITO aos seguintes parâmetros, de ambos os lados:   
- Baud Rate: 
- Flag START
- Framing
- Parity: none, even or odd
- Flag STOP: (1; 1,5 ou 2 bits)
- Endereçamento: por enquanto, já que temos uma comunicação 1:1, não será preocupação. Só precisamos "cruzar" RX e TX entre as partes.

////////////////////imagem do frame/////////////////////

***
## 1.3. COMENTÁRIOS E RECOMENDAÇÕES
  
Revelarei um segredo, só entre nós (🤦‍♂️): **UART tem mania de tabela ASCII**. A razão de ser desta predileção é a legibilidade humana. Diz aí, é mais palatável de ler qual das opções: 
> 1. "Alô!"; 
> 2. "41 6C F4 21" (HEX);
> 3. "65 108 244 33" (DEC); 
> 5. "101 154 364 41" (OCT);
> 6. "01000001 01101100 11110100 00100001" (BIN); ou 
> 7. "QWzDtCE=" (Base64).

Mais ainda, a formatação de texto trás embutido alguns comandos especiais que ficam aparentemente invisíveis, tais como: "\n" , "\c", "\t". Esta marcações de texto não fazem o menor sentido, caso se esteja estabelecendo a comunicação entre máquinas.   
***
# 2. DESENVOLVIMENTO

***
## 2.1. HARDWARE NECESSÁRIO

***
## 2.2. SOFTWARE E BIBLIOTECAS

***
## 2.3. CONSIDERAÇÕES DIVERSAS

***
# 3. CONCLUSÂO

***
## 3.1. REFERÊNCIAS 





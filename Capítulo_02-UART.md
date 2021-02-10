***
# 1. INTRODUÇÃO

> Aqui **estamos todos conectados** para sairmos melhores e mais fortes.

Vou começar este capítulo fazendo justiça  (🤦‍♂️) ao capítulo anterior. Mesmo no capítulo de introdução, que tinha por finalidade desenvolver _sketchs_ isolados, sem  interação com o mundo externo; se liga, houve conexão SIM: entre o Arduino e o PC (IDE Arduino) para carregar o programa. E, surpresa, esta comunicação se deu por UART (Universal Asynchrounous Receiver/Transmiter ou Receptor/Transmissor Universal Assíncrono) que serviu de suporte à ligação USB. 

***
## 1.1. OBJETIVOS

***
## 1.2. CARACTERÍSTICAS

Estamos desenvolvendo nosso trabalho sobre a plataforma Arduino UNO; portanto, dispomos dos pinos (RX<-0) e o pino (TX->1) que, em caso de necessidade,  devem ser os designados para efetivar a comunicação serial. É interessante saber que o Arduino possui esta funcionalidade de forma nativa, dispondo de hardware e software dedicados a executar a tarefa de comunicação serial. Portanto, não se faz necessário carregar uma biblioteca específica, a não ser que se precise utilizar um maior número de canais seriais. 

Caso seja necessário implementar maior número de canais de comunicação serial, recorra a biblioteca [<SoftwareSerial.h>](https://www.arduino.cc/en/Reference/SoftwareSerial). 

Agora, preciso que você esteja alerta. Conforme sua necessidade, não se trata somente da biblioteca. Precisamos entender um pouco sobre os , também será necessário a acréscimo de um hardware, comumente chamado FTDI, para ajustar o nível de tensão entre a porta TTL (3,3 ou 5 V) e a porta USB do computador. Verifique as especificidades de sua placa, pois conforme o modelo pode dispor de múltiplas portas seriais nativas.  

***
## 1.3. CUIDADOS E RECOMENDAÇÕES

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





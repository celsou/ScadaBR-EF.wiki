### AVISO IMPORTANTE: Esta página está defasada e só aplica ao Release 2 e versões mais antigas do ScadaBR-EF. A partir do Release 3, a NRJavaSerial já é adotada como padrão, substituindo a RXTX.
---
 
## O que é a NRJavaSerial?
NRJavaSerial é uma biblioteca Java para comunicação via interface serial (RS-232, RS-485, USB, etc). A NRJavaSerial é um _fork_ da biblioteca RXTX, que é a biblioteca usada por padrão no ScadaBR para a comunicação serial.

Para entendermos a NRJavaSerial, precisamos primeiramente entender, em linhas gerais, como funciona a RXTX. A RXTX é uma biblioteca Java que se divide em duas partes principais: o _código Java_ e o _código não-Java_ (bibliotecas nativas). O código Java está presente no arquivo `RXTXcomm.jar`. Esse código é invocado pelo programa Java que faz uso da RXTX para acessar a porta serial. O arquivo `RXTXcomm.jar`, por sua vez, invoca as bibliotecas nativas, que são bibliotecas não escritas em Java, responsáveis pelo acesso ao _hardware_ mais diretamente.

De forma genérica, poderíamos pensar no funcionamento da RXTX dessa forma:

`Seu programa Java --> Código Java da RXTX --> Bibliotecas nativas da RXTX --> Hardware`

Como as bibliotecas nativas são específicas para cada sistema operacional, é necessário instalar bibliotecas diferentes dependendo do sistema e da arquitetura. Some-se isso ao fato de que, às vezes, por descuido na instalação, o código Java é de uma versão diferente do código não-Java, o que pode causar incompatibilidade e impedir o funcionamento adequado da biblioteca. Um exemplo prático: no Ubuntu 18.04, a instalação do pacote `librxtx-java` instala as bibliotecas nativas da versão `2.2pre2` da RXTX, o que pode causar erros se o seu programa inclui o código Java da versão `2.1-7r2`.

A principal diferença que a NRJavaSerial apresenta é, portanto, a maneira que essa biblioteca lida com suas bibliotecas nativas. A NRJavaSerial **inclui dentro do arquivo JAR** as bibliotecas necessárias para diversos sistemas e arquiteturas. Essas bibliotecas são carregadas automaticamente conforme seja necessário, dispensando a instalação manual. Pelo fato de as bibliotecas já virem dentro do arquivo JAR, a possibilidade de ocorrer uma incompatibilidade de versão entre o código Java e não-Java é mínimo.

## Como substituir a RXTX pela NRJavaSerial?
A substituição da RXTX pela NRJavaSerial depende da versão do ScadaBR-EF que você está usando.

#### Release 3+
A partir do Release 3, a NRJavaSerial já é usada por padrão. Nenhuma alteração é necessária.

#### Versão testing (Release 2)
Se você é um entusiasta, sabe instalar arquivos WAR manualmente e quer apenas testar se o uso da NRJavaSerial funciona, sem se preocupar com estabilidade, você pode baixar a versão _testing_ do [Release 2 do ScadaBR-EF](https://github.com/celsou/ScadaBR-EF/releases/tag/v2). Esta versão já foi compilada no Eclipse usando a NRJavaSerial como padrão, bastando instalá-la no Tomcat e testar.

#### Outras versões do Release 2
Se você está usando uma versão do Release 2 que use a RXTX como padrão (por exemplo, as versões com instaladores para Windows/Linux), você pode testar a NRJavaSerial através do arquivo da biblioteca que foi (propositalmente) incluído na pasta `/webapps/ScadaBR/WEB-INF/lib` dentro do seu Tomcat.

Para isso: 
- Primeiro localize o arquivo `RXTXcomm.jar` e renomeie-o para `RXTXcomm.jar.old`. Isso irá desativar o uso da RXTX.
- Em seguida, renomeie o arquivo `nrjavaserial-5.2.1.jar.old` para `nrjavaserial-5.2.1.jar`. Isso irá ativar o uso da NRJavaSerial no lugar da RXTX.
- Reinicie o Tomcat para aplicar as alterações.

Este é um procedimento bastante seguro, uma vez que se algo não funcionar basta reverter os nomes originais dos arquivos para reabilitar o uso da RXTX.

#### Releases anteriores ao 2
Se você possui uma versão do ScadaBR-EF anterior a versão 2 e não quer atualizá-la (que pena!), você ainda pode usar a NRJavaSerial. Para isso, você deve:
- [Baixar a NRJavaSerial](https://github.com/NeuronRobotics/nrjavaserial/releases) de seu repositório oficial. Mover o arquivo `nrjavaserial-<versao_baixada>.jar` para dentro da pasta `/webapps/ScadaBR/WEB-INF/lib` no seu Tomcat.
- Renomear o arquivo `RXTXcomm.jar` par `RXTXcomm.jar.old`, para desabilitar o uso da RXTX.
- Reiniciar o Tomcat para aplicar as alterações.

Este é um procedimento bastante seguro, uma vez que se algo não funcionar basta apagar o arquivo `nrjavaserial-<versao_baixada>.jar` (ou mudar sua extensão para `.old`) e restaurar o nome original do arquivo `RXTXcomm.jar` para reabilitar o uso da RXTX.

## Muito legal! Então vai funcionar?
Embora eu realmente creia que são grandes as chances de a NRJavaSerial conseguir substituir a RXTX sem precisar alterar o código-fonte, é necessário deixar muito claro: **o uso da NRJavaSerial é completamente experimental, a mesma nunca passou por testes de comunicação no ScadaBR-EF e pode simplesmente não funcionar!** Este tutorial é destinado apenas a informar sobre a possibilidade dessa substituição, não é uma afirmação de que a mesma funciona.

**Use a NRJavaSerial por sua conta e risco!**
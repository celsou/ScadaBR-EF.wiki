## O protocolo Modbus Serial nas diferentes versões do ScadaBR

O protocolo Modbus Serial é um protocolo de comunicação via interface serial implementado no ScadaBR. Entretanto, existem vários relatos de usuários do ScadaBR de que este protocolo **não funciona na versão 1.1** (exemplos destes relatos você pode encontrar [aqui](http://forum.scadabr.com.br/t/modbus-serial-arduino-linux/1442/) e [aqui](http://forum.scadabr.com.br/t/modbus-rs485-rtu-nao-apresenta-nos-no-scadabr-resolvido/2652)). Além disso, aparentemente não é possível usar dois ou mais _data sources_ Modbus Serial nas versões em que o protocolo funciona corretamente.

Uma vez que o Modbus Serial não funciona adequadamente no ScadaBR 1.1 (que foi a base para o ScadaBR-EF), achamos necessário avisar de alguma forma aos usuários do ScadaBR-EF sobre este problema, para evitar frustrações desnecessárias. Assim, desde a primeira versão do ScadaBR-EF, o usuário que tentar acessar a página do _data source_ Modbus Serial irá se deparar com a seguinte mensagem de alerta:

![Mensagem de erro do data source Modbus Serial](https://i.ibb.co/F0gfDDV/Erro-mb-serial.png)

Até o Release 1 (inclusive) do ScadaBR-EF o acesso ao _data source_ Modbus Serial não era permitido.

## Release 2 e alterações experimentais

No Fórum do ScadaBR [circula um post](http://forum.scadabr.com.br/t/erro-no-driver-modbus-serial-na-versao-do-scadabr-1-1-0-rc-do-branches/1307) no qual supostamente foi divulgada a correção necessária para fazer o protocolo Modbus Serial voltar a funcionar no ScadaBR 1.1. No Release 2 do ScadaBR-EF essa alteração no código foi aplicada ao ScadaBR-EF. Entretanto, **essa modificação ainda não foi testada no ScadaBR-EF e é considerada experimenal**. Por isso, você continuará vendo a mensagem de alerta na página do _data source_ Modbus Serial, e só terá acesso à edição do _data source_ após ativar o **acesso experimental**.

Agora que você já sabe que essa alteração é experimental e pode ser instável (ou nem funcionar), veremos como acessá-la.

## Ativando o acesso experimental ao Modbus Serial
- Abra a página do _data source_ Modbus Serial
- A mensagem de alerta deve aparecer na sua tela. Nesse momento, aperte a combinação de teclas **Ctrl + Alt + X**
- Um alerta sobre o acesso experimental deve aparecer:

![Mensagem sobre o acesso experimental](https://i.ibb.co/pLR80jL/aviso-experimental.png)
- Clique em OK para fechar a mensagem.
- Pronto! Agora, os alertas desaparecerão e você terá acesso ao _data source_ Modbus Serial para testar seu funcionamento.

## Não funcionou! E agora?

Caso você tenha testado a implementação experimental e mesmo assim não tenha tido sucesso, você pode tentar outras abordagens para comunicar seu dispositivo:

- Está recebendo o erro **no rxtxSerial in java.library.path**? Falta [instalar as bibliotecas nativas da RXTX](http://rxtx.qbang.org/wiki/index.php/Download)*! Instalou e continua não funcionando? Que tal [testar a NRJavaSerial no lugar da RXTX](https://github.com/celsou/ScadaBR-EF/wiki/Substituindo-a-RXTX-pela-NRJavaSerial)?
- Use um adaptador Modbus Serial/Modbus TCP. O protocolo Modbus TCP funciona corretamente no ScadaBR. Esse adaptador pode ser um equipamento externo adquirido à parte ou um _software_ que roda no seu computador. Confira [este repositório](https://github.com/3cky/mbusd) se você usa Linux. Caso você use Windows 64-bit, eu encontrei [este repositório no GitHub](https://github.com/alttch/modbusgw/) que parece ser de um conversor Modbus Serial/Modbus TCP
- Se você usa Windows, pense em utilizar um servidor OPC DA**. O servidor OPC age como intermediário entre seu dispositivo e o ScadaBR. Existem servidores OPC [até para Arduino](https://www.embarcados.com.br/servidores-opc-para-arduino/)
- Se você tem um Arduino, também pode pensar em usar uma shield Ethernet (que possibilita usar o Arduino com Modbus TCP)

\* Os instaladores do ScadaBR-EF não instalam as bibliotecas nativas da RXTX, você deve fazer a instalação manual.

\** O ScadaBR não suporta OPC UA, que é a versão mais recente do protocolo OPC, com suporte a sistemas não-Windows (Linux, Mac, etc...)

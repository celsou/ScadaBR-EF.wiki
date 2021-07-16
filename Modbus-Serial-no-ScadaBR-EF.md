## O protocolo Modbus Serial nas diferentes versões do ScadaBR

O protocolo Modbus Serial é um protocolo de comunicação via interface serial implementado no ScadaBR. Entretanto, existem vários relatos de usuários do ScadaBR de que este protocolo **não funcionava na versão 1.1** (exemplos desses relatos você pode encontrar [aqui](http://forum.scadabr.com.br/t/modbus-serial-arduino-linux/1442/) e [aqui](http://forum.scadabr.com.br/t/modbus-rs485-rtu-nao-apresenta-nos-no-scadabr-resolvido/2652)). Além disso, aparentemente não é possível usar simultaneamente dois ou mais _data sources_ Modbus Serial nas versões do ScadaBR em que o protocolo funciona corretamente.

Uma vez que o Modbus Serial não funcionava adequadamente no ScadaBR 1.1 (que foi a base para o ScadaBR-EF), achamos necessário avisar de alguma forma aos usuários do ScadaBR-EF sobre este problema, para evitar frustrações desnecessárias. Assim, desde a primeira versão do ScadaBR-EF, o usuário que tentasse acessar a página do _data source_ Modbus Serial iria se deparar com a seguinte mensagem de alerta:

![Antiga mensagem de erro do data source Modbus Serial](https://i.ibb.co/F0gfDDV/Erro-mb-serial.png)

No Release 2 foram incluídas [alterações experimentais](http://forum.scadabr.com.br/t/erro-no-driver-modbus-serial-na-versao-do-scadabr-1-1-0-rc-do-branches/1307) na implementação do protocolo Modbus Serial. Entretanto, quando essas alterações foram testadas, mostraram-se insuficientes para corrigir o problema. Assim, foram necessárias mais alterações até que, no Release 3 do ScadaBR-EF, o protocolo Modbus Serial comunicou-se corretamente com um Arduino usado para testes, indicando que as correções funcionaram.

Assim, a partir do Release 3, a mensagem de alerta foi alterada. Agora é possível acessar a página de edição do _data source_ Modbus Serial, bem como desativar a mensagem de alerta se for conveniente:

![Nova mensagem de alerta do data source Modbus Serial](https://i.ibb.co/KLGScVH/Novo-warning-Modbus.png)

Vale, porém, ressaltar que não testamos se a limitação na utilização de mais de um dispositivo Modbus Serial simultaneamente ainda afeta o ScadaBR-EF.

## Não funcionou! E agora?

Antes de tudo precisamos relembrar que, embora desejemos que a comunicação Modbus Serial funcione, falhas podem ocorrer e não temos como assegurar que as correções que implementamos resolvam todos os problemas. Caso você tenha testado a implementação do Modbus Serial no ScadaBR-EF e mesmo assim não tenha tido sucesso, você pode tentar outras abordagens para comunicar seu dispositivo:

- Você pode usar um adaptador Modbus Serial/Modbus TCP. O protocolo Modbus TCP costuma funcionar melhor no ScadaBR do que a versão Serial. Um adaptador pode ser um equipamento externo adquirido à parte ou um _software_ que roda no seu computador. Confira [este repositório](https://github.com/3cky/mbusd) se você usa Linux. Caso você use Windows 64-bit, eu encontrei [este repositório no GitHub](https://github.com/alttch/modbusgw/) que parece ser de um conversor Modbus Serial/Modbus TCP
- Se você usa Windows, pense em utilizar um servidor OPC DA*. O servidor OPC age como intermediário entre seu dispositivo e o ScadaBR. Existem servidores OPC [até para Arduino](https://www.embarcados.com.br/servidores-opc-para-arduino/)
- Se você tem um Arduino, também pode pensar em usar uma shield Ethernet (que possibilita usar o Arduino com Modbus TCP)

\* O ScadaBR não suporta OPC UA, que é a versão mais recente do protocolo OPC, com suporte a sistemas não-Windows (Linux, Mac, etc...)

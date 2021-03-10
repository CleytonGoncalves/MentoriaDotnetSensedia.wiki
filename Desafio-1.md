## Conhecimentos essenciais
- Altere a porta que a aplicação roda para a porta 7070
    - **Por quê?:**
- Sabe como o `appsettings.json` é adicionado ao IConfiguration? Faça o mesmo com o arquivo `logsettings.json`. 
    - **Por quê?:**
Manipular a criação do IConfiguration é comum. Talvez sua aplicação precise consumir uma configuração de algo que é gerada externamente; ou você está construindo algo como o NLog, que [usa um arquivo de configuração separado](https://github.com/nlog/NLog/wiki/Configuration-file); outro exemplo é para logar erros de inicialização do host, você precisa [criar o logger manualmente](https://github.com/serilog/serilog-aspnetcore#instructions) antes de tudo. Se você quisesse que essa configuração do logger que está no link viesse do `appsettings`, uma alternativa seria criar o IConfiguration manualmente.


## Conhecimentos avançados
- Como criar um web app sem utilizar a classe `Startup.cs`?
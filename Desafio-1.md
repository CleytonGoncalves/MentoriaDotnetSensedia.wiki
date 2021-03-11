## Conhecimentos essenciais
- Altere a porta que a aplicação roda para a porta 7070/7071
    - **Por quê?:**
Por padrão a porta é 5000/5001. No entanto, muitas vezes você precisa rodar mais de uma aplicação ao mesmo tempo. Esse desafio te ajudará a entender as formas possíveis de fazer essa configuração, assim como 
- Sabe como o `appsettings.json` é adicionado ao IConfiguration? Faça o mesmo com o arquivo `logsettings.json`. 
    - **Por quê?:**
Manipular a criação do IConfiguration é comum. Talvez sua aplicação precise consumir uma configuração de algo que é gerada externamente; ou você está construindo algo como o NLog, que [usa um arquivo de configuração separado](https://github.com/nlog/NLog/wiki/Configuration-file);
    - Para um desafio extra e bem real, utilize o Serilog no projeto e faça um log *antes* de inicializar o host. Por padrão a estrutura de log é inicializada automaticamente dentro do DefaultBuilder do Host. Mas e se acontecer algum erro antes/durante a inicialização? O melhor seria [criar o logger manualmente](https://github.com/serilog/serilog-aspnetcore#instructions) antes de tudo. Faça essa configuração do LoggerConfiguration que está no link vir do `serilogsettings.json` através do IConfiguration :)

> No repositório há uma aplicação básica (criada a partir do template padrão) com uma leve modificação no `Program.cs`, `appsettings.json`, `logsettings.json`, `serilogsettings.json` para facilitar no desafio. Uma mensagem será escrita no console. Ele já possui todo os pacotes necessários inclusive para o parte extra com Serilog.


## Conhecimentos avançados
- Como criar um web app sem utilizar a classe `Startup.cs`?
## Host
- No template padrão, o Main() instancia um Host (objeto que gerencia toda a aplicação) com algumas configurações padrões:
    - Carrega configurações do `appsettings.json`, variáveis de ambiente, user secrets, e parâmetros do CLI
    - Configura logger e injeção de dependência padrão
    - Se for aplicação web, também configura o HTTP Server, add configurações do `Startup.cs`, e etc.
    - entre outros

[Leitura recomendada [MS DOCS]](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host?view=aspnetcore-5.0)

> Detalhe: existem 2 hosts, no entanto o *.NET Generic Host* é o usado atualmente. O outro chamado *ASP.NET Core Web Host* existe apenas para compatibilidade com versões anteriores do framework.

---
## HTTP Servers
- ASP.NET Core possui o servidor HTTP embarcado junto ao framework. Ele é o responsável por ouvir as requisições e as enviarem para o app.
    - Kestrel: é o padrão, multi-plataforma e de alta performance. É o único possível de ser utilizado no Linux/macOS, mas também pode ser utilizado no Windows **com** ou **sem** o IIS
    - IIS HTTP Server: para rodar com o IIS no modo *in-process* (dentro do próprio processo do IIS, o que dá algumas vantagens de performance)
    - HTTP.sys: alternativa Windows-only ao Kestrel, que oferece algumas funcionalidades que o Kestrel não possui, como compartilhamento de portas

Exemplo:

![image](https://user-images.githubusercontent.com/11809167/110644753-2e7cb600-8194-11eb-9bc0-1bd5eb4ea1b2.png)

![image](https://user-images.githubusercontent.com/11809167/110644777-32a8d380-8194-11eb-8e7e-992b3d00c51d.png)

[Leitura recomendada [MS DOCS]](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/servers/?view=aspnetcore-5.0&tabs=windows)

> Detalhe: O *IIS* e o *IIS HTTP Server* são coisas distintas. O primeiro é um proxy-reverso (assim como o Nginx ou o Apache), enquanto o segundo é um servidor HTTP (assim como o Kestrel ou o Tomcat) criado para rodar dentro do IIS.

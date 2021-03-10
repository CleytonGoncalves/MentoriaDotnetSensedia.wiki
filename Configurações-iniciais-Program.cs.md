## Host
- No template padrão, o Main() instancia um Host (que gerencia toda a aplicação) com algumas configurações padrões:
    - Carrega configurações do `appsettings.json`, variáveis de ambiente, user secrets, e parâmetros do CLI
    - Configura logger e injeção de dependência padrão
    - Se for aplicação web, também configura o HTTP Server, add configurações do `Startup.cs`, e etc.
    - entre outros

[Leitura recomendada [MS DOCS]](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host?view=aspnetcore-5.0)

> Detalhe: existem 2 hosts, no entanto o *.NET Generic Host* é o recomendado atualmente. O outro chamado *ASP.NET Core Web Host* existe apenas para compatibilidade com versões anteriores do framework.

---
## HTTP Servers
- ASP.NET Core possui o servidor HTTP embarcado junto ao framework. Ele é o responsável por ouvir as requisições e as enviarem para o app.
    - Kestrel: é o padrão, multi-plataforma e de alta performance. É o único possível de ser utilizado no Linux/macOS, mas também pode ser utilizado no Windows **com** ou **sem** o IIS.
    - IIS HTTP Server: para rodar com o IIS no modo *in-process* (dentro do próprio processo do IIS, o que dá algumas vantagens de performance)

[Leitura recomendada [MS DOCS]](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/servers/?view=aspnetcore-5.0&tabs=windows)

<p align="center">
  <img src="assets/omnitrix.svg" width="100%" alt="Tutz.dev, back-end developer: Java, Spring Boot, Python, Flask e Django. Tema Albedo, de Ben 10.">
</p>

<br>

<img src="assets/title-aliens.svg" width="100%" alt="Meus aliens favoritos">

<table align="center">
  <tr>
    <td align="center" valign="bottom"><img src="https://static.wikia.nocookie.net/ben10/images/4/48/Albedoofficial.png/revision/latest" height="230" alt="Albedo"></td>
    <td align="center" valign="bottom"><img src="https://static.wikia.nocookie.net/ben10/images/d/dd/Goop_albedo_omniverse.png/revision/latest" height="230" alt="Gosma"></td>
    <td align="center" valign="bottom"><img src="https://static.wikia.nocookie.net/ben10/images/e/e8/Negative_Ultimate_Humungousaur.png/revision/latest" height="230" alt="Enormossauro Supremo"></td>
    <td align="center" valign="bottom"><img src="https://static.wikia.nocookie.net/ben10/images/4/4e/Alien-gallery_ultimate_swampfire.png/revision/latest" height="230" alt="Fogo Fátuo Supremo"></td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="assets/name-albedo.svg" width="168" alt=""><br>
      <b>Do zero à produção</b><br>
      <sub>Criei o <a href="https://gomoprecos.com.br">Gomo</a>, um comparador de preços que está no ar, com mais de 2.300 testes.</sub>
    </td>
    <td align="center" valign="top">
      <img src="assets/name-gosma.svg" width="168" alt=""><br>
      <b>Eu me adapto</b><br>
      <sub>O <a href="https://github.com/Tutzdev/fluxo">Fluxo</a> lê extratos de banco bagunçados e aprende com cada correção.</sub>
    </td>
    <td align="center" valign="top">
      <img src="assets/name-enormossauro.svg" width="168" alt=""><br>
      <b>Aguento a multidão</b><br>
      <sub>No <a href="https://github.com/Tutzdev/seat-reservation">Seat Reservation</a>, mil pessoas podem clicar no mesmo assento: só uma leva.</sub>
    </td>
    <td align="center" valign="top">
      <img src="assets/name-fogo-fatuo.svg" width="168" alt=""><br>
      <b>Caiu? Eu volto</b><br>
      <sub>O <a href="https://github.com/Tutzdev/webhook-relay">Webhook Relay</a> reenvia o que falhou, sem sobrecarregar quem recebe.</sub>
    </td>
  </tr>
</table>

<br>

<img src="assets/title-sobre.svg" width="100%" alt="Sobre mim">

Sou desenvolvedor **back-end** e trabalho principalmente com **Java (Spring Boot)** e **Python (Flask e Django)**.

Gosto de pegar uma regra de negócio confusa e transformar em código que qualquer pessoa do time consegue **ler, testar e evoluir**. Cuido do sistema do começo ao fim: modelo os dados, desenho a API, escrevo os testes, penso na segurança e coloco em produção.

```java
public final class Tutz implements BackendDeveloper {

    @Override
    public Set<String> languages() {
        return Set.of("Java 21", "Python 3");
    }

    @Override
    public Set<String> frameworks() {
        return Set.of("Spring Boot", "Spring Security", "Spring Data JPA", "Flask", "Django");
    }

    @Override
    public List<Principle> principles() {
        return List.of(CLEAN_CODE, EFFECTIVE_JAVA, SOLID, TESTED_BUSINESS_RULES, SECURE_BY_DEFAULT);
    }

    @Override
    public String motto() {
        return "Código é lido muito mais vezes do que é escrito.";
    }
}
```

<br>

<img src="assets/title-principios.svg" width="100%" alt="Como eu escrevo código">

| Princípio | Na prática |
| --- | --- |
| **Clean Code** | Nomes que revelam intenção, métodos curtos com uma responsabilidade só, nada de número mágico. Se o código precisa de comentário pra ser entendido, eu reescrevo o código. |
| **Effective Java** | Imutabilidade por padrão (`record`, `final`, `List.copyOf`), static factories e builders, composição em vez de herança, `Optional` só em retorno, `equals`/`hashCode` coerentes e validação que falha cedo. |
| **SOLID** | Injeção por construtor, dependência de abstrações, classes coesas e baixo acoplamento entre módulos. |
| **Testes** | JUnit 5 e Mockito em cima da regra de negócio, testes de integração com banco real e cenários de erro tratados como cidadãos de primeira classe. |
| **API previsível** | REST com recursos bem nomeados, status HTTP corretos, erros padronizados com Problem Details (RFC 9457), paginação e versionamento. |
| **Segurança** | Spring Security, JWT ou sessão com CSRF, senhas com BCrypt, validação na borda, rate limiting e segredos fora do código. |
| **Dados** | Migrações versionadas com Flyway, modelagem pensada nas consultas, índices certos e zero N+1. |

<br>

<img src="assets/title-arquitetura.svg" width="100%" alt="Arquitetura">

- **Camadas com fronteiras claras:** entrada, aplicação, domínio e infraestrutura. O domínio não conhece framework.
- **Ports & Adapters** quando o domínio pede; um **monólito modular** bem organizado antes de pensar em microsserviços.
- **DTOs na borda** e mapeamento explícito: entidade nunca vaza pela API.
- **Rotinas agendadas e processamento paralelo** com controle de concorrência e reprocessamento seguro.
- **Multi-tenant** com isolamento de dados por cliente.
- **CI/CD** com GitHub Actions e deploy em VPS Linux com Nginx como proxy reverso.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#17131A','primaryTextColor':'#F4F0F2','primaryBorderColor':'#FF1F3D','lineColor':'#FF1F3D','clusterBkg':'#0D0B0E','clusterBorder':'#7A0A1B','edgeLabelBackground':'#17131A','fontFamily':'monospace'}}}%%
flowchart LR
    C([Cliente]) -->|HTTP / JSON| IN
    subgraph APP[Aplicação]
        IN[Entrada<br/>controllers · DTOs · validação]
        UC[Casos de uso<br/>orquestração · transações]
        D[Domínio<br/>entidades · regras · value objects]
        P{{Ports<br/>interfaces}}
        IN --> UC --> D
        UC --> P
    end
    OUT[Adapters de saída<br/>JPA · clients HTTP · jobs] -. implementa .-> P
    OUT --> DB[(PostgreSQL)]
```

<br>

<img src="assets/title-stack.svg" width="100%" alt="Arsenal">

<table>
  <tr>
    <td><b>Linguagens</b></td>
    <td>
      <img src="assets/stack/java.svg" width="88" alt="Java 21">
      <img src="assets/stack/python.svg" width="88" alt="Python">
      <img src="assets/stack/sql.svg" width="88" alt="SQL">
    </td>
  </tr>
  <tr>
    <td><b>Java</b></td>
    <td>
      <img src="assets/stack/spring-boot.svg" width="88" alt="Spring Boot">
      <img src="assets/stack/spring-security.svg" width="88" alt="Spring Security">
      <img src="assets/stack/spring-data-jpa.svg" width="88" alt="Spring Data JPA">
      <img src="assets/stack/hibernate.svg" width="88" alt="Hibernate">
      <img src="assets/stack/maven.svg" width="88" alt="Maven">
    </td>
  </tr>
  <tr>
    <td><b>Python</b></td>
    <td>
      <img src="assets/stack/flask.svg" width="88" alt="Flask">
      <img src="assets/stack/django.svg" width="88" alt="Django">
    </td>
  </tr>
  <tr>
    <td><b>Dados</b></td>
    <td>
      <img src="assets/stack/postgresql.svg" width="88" alt="PostgreSQL">
      <img src="assets/stack/flyway.svg" width="88" alt="Flyway">
    </td>
  </tr>
  <tr>
    <td><b>Testes</b></td>
    <td>
      <img src="assets/stack/junit5.svg" width="88" alt="JUnit 5">
      <img src="assets/stack/mockito.svg" width="88" alt="Mockito">
      <img src="assets/stack/pytest.svg" width="88" alt="Pytest">
    </td>
  </tr>
  <tr>
    <td><b>Infra</b></td>
    <td>
      <img src="assets/stack/docker.svg" width="88" alt="Docker">
      <img src="assets/stack/github-actions.svg" width="88" alt="GitHub Actions">
      <img src="assets/stack/nginx.svg" width="88" alt="Nginx">
      <img src="assets/stack/linux.svg" width="88" alt="Linux">
      <img src="assets/stack/git.svg" width="88" alt="Git">
    </td>
  </tr>
</table>

<br>

<img src="assets/title-contato.svg" width="100%" alt="Transmissão">

Quer trocar ideia sobre back-end, arquitetura ou um projeto? Me chama:

<p>
  <a href="https://github.com/Tutzdev"><img src="https://img.shields.io/badge/GitHub-Tutzdev-17131A?style=for-the-badge&logo=github&logoColor=FF1F3D&labelColor=17131A&color=7A0A1B" alt="GitHub Tutzdev"></a>
  <!-- Coloque seu LinkedIn e e-mail aqui:
  <a href="https://www.linkedin.com/in/SEU-USUARIO"><img src="https://img.shields.io/badge/LinkedIn-17131A?style=for-the-badge&logo=linkedin&logoColor=FF1F3D" alt="LinkedIn"></a>
  <a href="mailto:SEU@EMAIL.COM"><img src="https://img.shields.io/badge/E--mail-17131A?style=for-the-badge&logo=gmail&logoColor=FF1F3D" alt="E-mail"></a>
  -->
</p>

> *"Make it work, make it right, make it fast."* — Kent Beck

<p align="center">
  <img src="assets/ending.svg" width="100%" alt="O original sou eu.">
</p>

<p align="center"><sub>Projeto de fã, sem fins comerciais. Ben 10 e seus personagens pertencem ao Cartoon Network. Imagens: <a href="https://ben10.fandom.com">Ben 10 Wiki</a>.</sub></p>

# RestauranteApp

Sistema completo de gerenciamento para restaurantes, abrangendo desde o fluxo de pedidos no totem de autoatendimento até a gestão da cozinha, entregas e painel administrativo.

## 🏗️ Arquitetura do Projeto

O sistema é composto por uma arquitetura separada entre **Frontend** e **Backend**:

- **Frontend:** Desenvolvido em **Angular**, estruturado em componentes para diferentes perfis de acesso (Cliente, Cozinha, Entregadores, Gerente).
- **Backend:** API RESTful desenvolvida em **Java** com **Spring Boot**, responsável pelas regras de negócio, persistência de dados e controle de acesso.
- **Banco de Dados:** MySQL.

## 🚀 Como Executar o Projeto Localmente

Para rodar a aplicação em ambiente de desenvolvimento, é necessário executar o backend e o frontend simultaneamente.

### Pré-requisitos
- Java Development Kit (JDK 17 ou superior)
- Node.js e Angular CLI instalados
- MySQL Server (Local ou Nuvem)

---

### 1. Configuração do Banco de Dados

O backend pode se conectar a um banco local ou a uma instância na nuvem (como o Aiven). Configure as credenciais no arquivo de propriedades do backend (`src/main/resources/application.properties`).

> ⚠️ **Aviso de Segurança:** Nunca exponha senhas reais ou credenciais de produção no GitHub. Utilize variáveis de ambiente ou substitua pelos seus dados locais.

**Exemplo de configuração (MySQL Local):**
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/defaultdb?useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=SUA_SENHA_LOCAL
spring.jpa.hibernate.ddl-auto=update
## 👥 Contribuidores

- **Jonathan Elias** ([@jonathan-elias-tito](https://github.com/jonathan-elias-tito))
- **Kelvin** ([@Kel106914](https://github.com/Kel106914))
## 🏪 Implementação em Ambiente Real

O sistema foi implementado e testado em operação durante um período num estabelecimento físico, com a interface em execução num totem de autoatendimento e o fluxo integrado ao funcionamento e à gestão do local, contando com a colaboração do meu amigo e o apoio do proprietário do estabelecimento.

<p align="center">
  <img src="docs/923816c1-01c9-4cae-b0ca-bc95eb388a51.jpg" alt="Equipa e proprietário junto ao totem com a interface de pedidos ativa no estabelecimento" width="48%" />
  <img src="docs/a2d288ff-cd89-4ad5-94c1-44093ee9dad0.jpg" alt="Configuração e inicialização no totem com Ventoy" width="48%" />
</p>

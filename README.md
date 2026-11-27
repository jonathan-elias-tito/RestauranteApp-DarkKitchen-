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

O sistema foi implementado e testado em operação por um período em um estabelecimento físico, com a interface rodando em um totem de autoatendimento e o fluxo integrado ao funcionamento e à gestão do local, contando com a parceria do meu amigo e o apoio do proprietário do estabelecimento.
<img width="1600" height="1200" alt="WhatsApp Image 2026-11-21 at 19 32 34" src="https://github.com/user-attachments/assets/0e37d760-1f7e-4f15-97e3-094153c376eb" />
<img width="720" height="1600" alt="WhatsApp Image 2026-11-21 at 20 22 47" src="https://github.com/user-attachments/assets/3ea96fc9-fea1-41d8-8bef-4c57386a53c5" />


# Sistema de Reservas de Voo ✈️

Projeto acadêmico desenvolvido para a disciplina de Programação de Soluções Computacionais (A3), no curso de Análise e Desenvolvimento de Sistemas. O sistema gerencia contas de clientes e reservas de viagem, aplicando conceitos de Programação Orientada a Objetos, persistência de dados em banco relacional e arquitetura em camadas.

## 🌐 Demonstração

**Site:** https://portfolio-tau-steel-45.vercel.app

> ⚠️ Use apenas dados inventados e uma senha que você não use em outro lugar. A demonstração não exige login, então qualquer visitante pode ver, editar e excluir os cadastros.
>
> O primeiro acesso pode levar cerca de um minuto, enquanto a API é iniciada.

## 📋 Sobre o projeto

O sistema nasceu como uma aplicação de console em Java, com conexão direta ao banco via JDBC. Depois foi migrado para uma arquitetura em camadas (Controller → Service → Repository), exposto como uma **API REST** com Spring Boot e ganhou uma **interface web em React**. O modo console continua disponível.

## ✨ Funcionalidades

| Funcionalidade | Web (React) | API REST | Console |
|---|:---:|:---:|:---:|
| Cadastrar, listar, editar e excluir clientes | ✅ | ✅ | ✅ |
| Login | | ✅ | ✅ |
| Criar, consultar, editar e excluir reservas | | ✅ | ✅ |

No console, o cadastro é feito pelo próprio cliente, e a listagem e a edição ficam no menu do administrador.

## 🛠️ Tecnologias utilizadas

- **Java 21**
- **Spring Boot**: framework para a API REST
- **Maven**: gerenciamento de dependências e build
- **PostgreSQL**: armazenamento e persistência dos dados
- **JDBC**: conexão entre a aplicação Java e o banco de dados
- **React** e **Vite**: interface web

## 🏗️ Arquitetura

```
React (navegador)  →  Controller  →  Service  →  Repository  →  PostgreSQL
                      Menu console  ↗
```

- **Controller**: expõe os endpoints HTTP (`ContaController`, `ReservaController`)
- **Service**: regras de negócio (`GerenciadorContas`, `GerenciadorReservas`)
- **Repository**: acesso a dados via JDBC (`ContaRepository`, `ReservaRepository`)
- **Model**: entidades do domínio (`Cliente`, `Pessoa`, `Reserva`)

## ✅ Pré-requisitos

- [JDK 21+](https://www.oracle.com/java/technologies/downloads/)
- [Maven](https://maven.apache.org/download.cgi)
- [PostgreSQL](https://www.postgresql.org/download/)
- [Node.js](https://nodejs.org/) 20.19+ ou 22.12+ (para a interface web)

## 🚀 Como executar

### Backend

1. Clone o repositório:
   ```bash
   git clone https://github.com/Theusith/portfolio.git
   cd portfolio/flight-reservation-system/Projeto-A3-Psc/sistema-ReserV
   ```

2. Crie o banco de dados e as tabelas (comandos para o `psql`):
   ```sql
   CREATE DATABASE sistema_reserv;
   \c sistema_reserv

   CREATE TABLE usuarios (
       id SERIAL PRIMARY KEY,
       nome VARCHAR(100) NOT NULL,
       cpf VARCHAR(20) NOT NULL,
       email VARCHAR(100) NOT NULL,
       senha VARCHAR(100) NOT NULL,
       tipo VARCHAR(20) NOT NULL,
       matricula VARCHAR(20)
   );

   CREATE TABLE reservas (
       idReservas SERIAL PRIMARY KEY,
       idCliente INTEGER NOT NULL REFERENCES usuarios(id),
       origem VARCHAR(100) NOT NULL,
       destino VARCHAR(100) NOT NULL,
       dataViagem DATE NOT NULL
   );
   ```

3. Configure as credenciais do banco:
   ```bash
   cp src/main/resources/application.properties.example src/main/resources/application.properties
   ```
   Edite o arquivo `application.properties` recém-criado com seu usuário e senha do PostgreSQL. **Esse arquivo não deve ser commitado.**

4. Escolha como executar:

   **Modo API REST** (sobe um servidor em `http://localhost:8080`):
   ```bash
   mvn spring-boot:run
   ```

   **Modo console** (menu interativo no terminal):
   ```bash
   mvn compile exec:java -Dexec.mainClass="Service.Main"
   ```
   O modo console não lê o `application.properties`. Ele usa os valores padrão de `Conexao.java` (banco `sistema_reserv` em `localhost:5432`, usuário `sith`, sem senha). Se o seu PostgreSQL for diferente, ajuste esses valores localmente.

### Interface web

Com a API rodando, abra outro terminal na raiz do repositório:

```bash
cd flight-reservation-system/frontend
npm install
npm run dev
```

Depois acesse `http://localhost:5173`.

## 📡 Endpoints da API

| Método | Rota | Descrição |
|---|---|---|
| POST | `/contas` | Cadastra um novo cliente |
| GET | `/contas` | Lista todos os clientes |
| GET | `/contas/{id}` | Busca um cliente pelo ID |
| PUT | `/contas/{id}` | Atualiza um cliente (senha em branco mantém a atual) |
| DELETE | `/contas/{id}` | Remove um cliente e as reservas dele |
| POST | `/contas/login` | Autentica um usuário |
| POST | `/reservas` | Cria uma nova reserva (data no formato `dd/MM/aaaa`) |
| GET | `/reservas/cliente/{idCliente}` | Lista reservas de um cliente |
| PUT | `/reservas/{idReserva}/cliente/{idCliente}` | Atualiza uma reserva |
| DELETE | `/reservas/{idReserva}` | Remove uma reserva |
| DELETE | `/reservas/cliente/{idCliente}` | Remove todas as reservas de um cliente |

## 📁 Estrutura do projeto

```
portfolio/
├── flight-reservation-system/
│   ├── frontend/                     # Interface web (React + Vite)
│   │   └── src/
│   │       ├── components/           # Lista e formulário de clientes
│   │       └── services/api.js       # Chamadas à API
│   └── Projeto-A3-Psc/
│       └── sistema-ReserV/           # Backend (Java)
│           ├── pom.xml
│           └── src/main/
│               ├── java/
│               │   ├── Conexao/      # Conexão JDBC + configuração via Spring
│               │   ├── Controller/   # Endpoints REST
│               │   ├── Model/        # Entidades do domínio
│               │   ├── Repository/   # Acesso a dados
│               │   └── Service/      # Regras de negócio + menu console
│               └── resources/
│                   └── application.properties.example
└── README.md
```

## 🧭 Próximos passos

- Tela de reservas na interface web
- Autenticação nas rotas da API e senhas armazenadas com hash
- Testes automatizados

## 👥 Colaboradores

Projeto desenvolvido em grupo para a disciplina de Programação de Soluções Computacionais.

- [Matheus Oliveira da Silva Costa](https://github.com/Theusith)
- [Alef Cezario](https://github.com/alefcezario)
- [brenerluciano](https://github.com/brenerluciano)

## 📚 Aprendizados

Este projeto começou como uma das primeiras aplicações práticas de Programação Orientada a Objetos e integração com banco de dados relacional. Posteriormente, evoluiu para explorar arquitetura em camadas, construção de APIs REST com Spring Boot e consumo dessa API com React, incluindo boas práticas como separação de responsabilidades e gerenciamento seguro de credenciais.

# 🅿️ Controle de Estacionamento - API

<p align="center">
  <img src="https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Spring_Boot-3.5.4-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven">
  <img src="https://img.shields.io/badge/Status-Conclu%C3%ADdo-success?style=for-the-badge" alt="Status">
</p>

<p align="center">
  API REST desenvolvida em Java com Spring Boot para controlar a entrada e saída de veículos
  em um estacionamento, calculando automaticamente o valor a ser cobrado pelo tempo de permanência.
</p>

---

## 📑 Sumário

- [Sobre o Projeto](#-sobre-o-projeto)
- [Funcionalidades](#-funcionalidades)
- [Tecnologias Utilizadas](#️-tecnologias-utilizadas)
- [Modelo de Dados](#️-modelo-de-dados)
- [Regra de Cobrança](#-regra-de-cobrança)
- [Arquitetura](#️-arquitetura)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Pré-requisitos](#️-pré-requisitos)
- [Como Executar](#-como-executar)
- [Endpoints da API](#-endpoints-da-api)
- [Exemplo de Uso](#-exemplo-de-uso)
- [Melhorias Futuras](#-melhorias-futuras)
- [Autor](#-autor)
- [Licença](#-licença)

---

## 📖 Sobre o Projeto

A **Controle de Estacionamento API** é uma aplicação desenvolvida em **Java** com **Spring Boot**, criada para simular o gerenciamento de entrada e saída de veículos em um estacionamento.

O sistema registra o horário de **entrada** de cada veículo, e ao registrar a **saída**, calcula automaticamente o **tempo de permanência** e o **valor total** a ser cobrado, com base em um valor fixo por hora. Os dados são persistidos em um banco **MySQL** através do Spring Data JPA.

Este projeto foi desenvolvido como atividade acadêmica para praticar desenvolvimento de APIs REST com Spring Boot, arquitetura em camadas (Controller / Service / Repository) e manipulação de datas com a API `java.time`.

---

## ✨ Funcionalidades

- 🚗 Registro de entrada de veículos
- 🕒 Registro de saída, com cálculo automático do tempo de permanência
- 💰 Cálculo automático do valor a pagar com base no tempo estacionado
- 📋 Listagem de todos os veículos registrados
- 💾 Persistência dos dados em banco MySQL

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Função |
|---|---|
| **Java 17** | Linguagem principal do projeto |
| **Spring Boot 3.5.4** | Framework principal da aplicação |
| **Spring Web** | Construção da API REST |
| **Spring Data JPA** | Camada de persistência de dados |
| **MySQL** | Banco de dados relacional |
| **Lombok** | Disponível no projeto para redução de código repetitivo |
| **Maven** | Gerenciamento de dependências e build |

---

## 🗂️ Modelo de Dados

A entidade principal do sistema é `Veiculos`:

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `Long` (auto gerado) | Identificador único do registro |
| `placa` | `String` | Placa do veículo |
| `entrada` | `LocalDateTime` | Data/hora de entrada, definida automaticamente pelo sistema |
| `saida` | `LocalDateTime` | Data/hora de saída, definida automaticamente ao registrar a saída |
| `valorPorHora` | `double` | Valor cobrado por hora (fixo em R$ 25,00 na regra atual) |
| `tempoPermanecido` | `Integer` | Tempo de permanência, calculado em minutos |
| `valorTotal` | `Double` | Valor total calculado a partir do tempo de permanência |

---

## 💰 Regra de Cobrança

Ao registrar a saída de um veículo, o método `calcularValor()` da entidade `Veiculos` executa o seguinte cálculo:

1. Calcula a diferença entre `entrada` e `saida` em minutos (`tempoPermanecido`);
2. Converte os minutos em horas (`minutos / 60.0`);
3. Multiplica as horas pelo `valorPorHora` para obter o `valorTotal`.

> ℹ️ Atualmente, o valor por hora é definido automaticamente como **R$ 25,00** no momento do registro de entrada, diretamente no `VeiculoController`.

---

## 🏛️ Arquitetura

O projeto segue a arquitetura em camadas padrão do Spring Boot:

| Camada | Classe | Responsabilidade |
|---|---|---|
| **Controller** | `VeiculoController` | Expõe os endpoints REST em `/veiculos` |
| **Service** | `VeiculoService` | Concentra a lógica de negócio (registrar entrada/saída, listar) |
| **Repository** | `VeiculoRepository` | Interface JPA para acesso ao banco de dados |
| **Model** | `Veiculos` | Entidade que representa o veículo estacionado e o cálculo de valor |
| **Application** | `ControleApplication` | Classe principal que sobe a aplicação Spring Boot |

---

## 📂 Estrutura do Projeto

```text
controleEstacionamento/
│
└── controle/controle/
    ├── src/
    │   ├── main/
    │   │   ├── java/com/estacionamento/controle/
    │   │   │   ├── ControleApplication.java     # Classe principal
    │   │   │   ├── controller/
    │   │   │   │   └── VeiculoController.java   # Endpoints REST
    │   │   │   ├── service/
    │   │   │   │   └── VeiculoService.java       # Regras de negócio
    │   │   │   ├── repository/
    │   │   │   │   └── VeiculoRepository.java     # Acesso a dados (JPA)
    │   │   │   └── model/
    │   │   │       └── Veiculos.java              # Entidade + cálculo de valor
    │   │   └── resources/
    │   │       └── application.properties
    │   └── test/
    │       └── java/com/estacionamento/controle/
    │           └── ControleApplicationTests.java
    │
    ├── pom.xml
    ├── mvnw
    └── mvnw.cmd
```

---

## ⚙️ Pré-requisitos

Antes de executar o projeto, certifique-se de possuir:

- Java JDK 17 ou superior
- Maven
- MySQL Server rodando localmente
- IntelliJ IDEA (recomendado) ou outra IDE compatível com Java

---

## 🚀 Como Executar

**1. Clone o repositório**
```bash
git clone https://github.com/juanoliveira0020/Controle-Estacionamento-API.git
```

**2. Entre na pasta do projeto**
```bash
cd Controle-Estacionamento-API/controleEstacionamento/controle/controle
```

**3. Crie o banco de dados**

Diferente de outros projetos do autor, aqui o banco **não** é criado automaticamente. Crie-o manualmente antes de rodar a aplicação:

```sql
CREATE DATABASE estacionamento;
```

**4. Configure as credenciais**

O arquivo `src/main/resources/application.properties` já vem configurado com:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/estacionamento
spring.datasource.username=root
spring.datasource.password=root
```

Ajuste usuário e senha conforme a sua instalação do MySQL.

**5. Execute o projeto**

Pelo Maven Wrapper:
```bash
./mvnw spring-boot:run
```

Ou execute a classe principal diretamente pela IDE:
```
ControleApplication.java
```

**6. Acesse a aplicação**

A API estará disponível em:
```
http://localhost:8080
```

---

## 📌 Endpoints da API

| Método | Endpoint | Descrição |
|---|---|---|
| `GET` | `/veiculos` | Lista todos os veículos registrados |
| `POST` | `/veiculos/entrada` | Registra a entrada de um veículo |
| `PUT` | `/veiculos/saida/{id}` | Registra a saída do veículo e calcula o valor devido |

> ℹ️ A API atual não possui endpoints de busca por ID, atualização de dados ou exclusão de registros — apenas o fluxo de entrada, saída e listagem.

---

## 🧪 Exemplo de Uso

**1. Registrar entrada** — `POST /veiculos/entrada`

```json
{
  "placa": "ABC1234"
}
```

**Resposta** — `201 Created`
```json
{
  "id": 1,
  "placa": "ABC1234",
  "entrada": "2026-07-26T14:30:00",
  "saida": null,
  "valorPorHora": 25.0,
  "tempoPermanecido": null,
  "valorTotal": null
}
```

**2. Registrar saída** — `PUT /veiculos/saida/1`

**Resposta** — `200 OK`
```json
{
  "id": 1,
  "placa": "ABC1234",
  "entrada": "2026-07-26T14:30:00",
  "saida": "2026-07-26T16:00:00",
  "valorPorHora": 25.0,
  "tempoPermanecido": 90,
  "valorTotal": 37.5
}
```

> 💡 Caso o `id` informado não exista, a API retorna `404 Not Found`.

---

## 🚀 Melhorias Futuras

- [ ] Endpoint de busca de veículo por ID
- [ ] Endpoint de exclusão de registros
- [ ] Valor por hora configurável (por tipo de veículo ou vaga)
- [ ] Validação de dados de entrada (Bean Validation)
- [ ] Tratamento global de exceções (`@ControllerAdvice`)
- [ ] Controle de vagas disponíveis
- [ ] Documentação com Swagger/OpenAPI
- [ ] Testes unitários e de integração
- [ ] Dockerização do projeto

---

## 👨‍💻 Autor

**Juan Oliveira**

[![GitHub](https://img.shields.io/badge/GitHub-juanoliveira0020-181717?style=flat&logo=github)](https://github.com/juanoliveira0020)

---

## 📄 Licença

Este projeto foi desenvolvido para fins acadêmicos e de aprendizado.

Sinta-se à vontade para utilizá-lo como referência para estudos sobre Java, Spring Boot e APIs REST.

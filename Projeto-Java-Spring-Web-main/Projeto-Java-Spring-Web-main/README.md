# Sistema Web para Gerenciamento de Tarefas

Aplicação frontend para gerenciamento de tarefas (To-Do List), desenvolvida com Angular.

<p align="center">  
  <img src="https://img.shields.io/badge/Angular-20-red?style=for-the-badge&logo=angular" alt="Angular 20">  
  <img src="https://img.shields.io/badge/TypeScript-5.9-blue?style=for-the-badge&logo=typescript" alt="TypeScript">  
  <img src="https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">  
  <img src="https://img.shields.io/badge/CSS3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">  
</p>

<details>  
  <summary><strong>📋 Sobre este Projeto</strong></summary>  
  <br>  
  Este repositório contém a interface frontend da aplicação “Lista de Tarefas”. A aplicação consome uma API REST para proporcionar uma experiência prática e intuitiva, permitindo que os usuários adicionem, editem e organizem suas tarefas facilmente.  

  O projeto foi criado com base no tutorial "Projeto Aplicação Full Stack" do professor Ricardo Tec.  
</details>

## 🏗️ Estrutura Geral

A solução é dividida em três repositórios independentes, cada um com sua responsabilidade específica:

- **Frontend:** Interface web construída em Angular para interação com o usuário.  
- **Backend:** API REST desenvolvida com Spring Boot que gerencia a lógica e o armazenamento dos dados.  
  - Repositório Backend: [https://github.com/ZagoGiovanni/Projeto-Java-Spring-API](https://github.com/ZagoGiovanni/Projeto-Java-Spring-API)  
- **Desktop:** Aplicativo desktop para gerenciamento de tarefas.  
  - Repositório Desktop: [https://github.com/ZagoGiovanni/Projeto-Java-Spring-Desktop](https://github.com/ZagoGiovanni/Projeto-Java-Spring-Desktop)  

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** Java 21  
- **Framework:** Spring Boot 3  
- **Banco de Dados:**  
  - H2 (para desenvolvimento)  
  - PostgreSQL (para produção)  
- **Gerenciador de Dependências:** Maven  
- **ORM:** Spring Data JPA com Hibernate  

## 🚀 Instruções para Execução

### Requisitos

Antes de iniciar, tenha certeza de que os seguintes softwares estão instalados:

- [Node.js e npm](https://nodejs.org/en/) — versão LTS recomendada.  
- [Angular CLI](https://angular.io/cli) — versão 20 ou superior.  
- [Git](https://git-scm.com/downloads)  

### Como executar

1. Clone este repositório:  
    ```bash  
    git clone https://github.com/ZagoGiovanni/Projeto-Java-Spring-Web.git  
    ```  

2. Entre na pasta do projeto:  
    ```bash  
    cd lista-tarefas-api  
    ```  

3. Configure o banco de dados editando o arquivo `src/main/resources/application.properties`.  

4. Rode o projeto:  
    ```bash  
    mvn spring-boot:run  
    ```  

5. A aplicação ficará disponível em `http://localhost:8080`.  

## Autor

**Kauan de padua lourenti**  

- GitHub: [https://github.com/ZagoGiovanni](https://github.com/KauanLourenti)  

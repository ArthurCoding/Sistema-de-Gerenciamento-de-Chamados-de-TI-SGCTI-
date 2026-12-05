# SGCTI – Sistema de Gerenciamento de Chamados de TI

> **Avaliação Subjetiva NP2**
> Centro Universitário Ateneu (UniAteneu) · Laboratório de Programação Orientada a Objetos · Professor Carlos Elmen
> Projeto acadêmico em grupo.

## 1. Sobre o projeto
Sistema web para registrar, acompanhar e resolver chamados de suporte técnico, com cadastro de técnicos e usuários e relatórios em PDF.

## 2. Tecnologias
Java 17, Spring Boot 3.3.5, MySQL 8.0.16+, JDBC (JdbcTemplate), OpenPDF, HTML/CSS/JavaScript e Maven.

## 3. CRUD implementado
| Entidade | Criar | Ler | Atualizar | Excluir | Requisitos |
|---|---|---|---|---|---|
| Técnico | `POST /api/tecnicos` | `GET /api/dados` | `PUT /api/tecnicos/{id}` | `DELETE /api/tecnicos/{id}` | RF01 a RF04 |
| Usuário solicitante | `POST /api/usuarios` | `GET /api/dados` | `PUT /api/usuarios/{id}` | `DELETE /api/usuarios/{id}` | RF05 a RF08 |
| Chamado | `POST /api/chamados` | `GET /api/dados` | `PUT /api/chamados/{id}` | `DELETE /api/chamados/{id}` | RF09 a RF12 |

## 4. Outras funcionalidades
- Atribuição de técnico e atualização de status (RF13 e RF14).
- Histórico e filtros por status, técnico e período (RF15 e RF16).
- Relatórios por período, técnico e status, com exportação em PDF (RF17 a RF19).

## 5. Regras de negócio
| Regra | Descrição |
|---|---|
| RN01 | Todo chamado tem um usuário solicitante |
| RN02 | Um chamado tem apenas um técnico por vez |
| RN03 | Todo chamado inicia como "Aberto" |
| RN04 | Apenas técnicos mudam para "Em Atendimento" ou "Resolvido" |
| RN05 | A data de fechamento só é preenchida na resolução |
| RN06 | Chamados resolvidos não podem ser excluídos |

## 6. Estrutura do projeto (MVC em camadas)
```text
pom.xml                          dependências e build
database/
  sgcti_db.sql                   cria o banco e as tabelas
  dados_exemplo.sql              dados de teste (opcional)
src/main/java/br/edu/uniateneu/sgcti/
  SgctiApplication.java          inicia o sistema
  controller/                    recebe as requisições
  service/                       regras de negócio e PDF
  dao/                           acesso ao banco
  model/                         Chamado, Técnico, Usuário
src/main/resources/
  application.properties         configuração do banco
  static/index.html              tela do sistema
```

## 7. Como rodar
Instalar Java 17 (JDK), MySQL Server 8 com Workbench e IntelliJ IDEA (ou Eclipse com Maven).

1. No MySQL Workbench, executar `database/sgcti_db.sql`.
2. Executar `database/dados_exemplo.sql` (opcional).
3. Abrir na IDE a pasta que contém o `pom.xml` e aguardar o download das dependências.
4. Criar a variável de ambiente `DB_PASSWORD` com a senha do MySQL (e `DB_USER`, se não for `root`).
5. Executar a classe `SgctiApplication`.
6. Abrir http://localhost:8080

> Se o banco `sgcti_db` já foi criado por um script antigo, execute `DROP DATABASE sgcti_db;` antes (apaga os dados).

## 8. Como testar
1. **Solicitante:** abrir um chamado.
2. **Administrador:** atribuir um técnico.
3. **Técnico:** iniciar o atendimento e registrar a solução.
4. **Administrador:** conferir o status e exportar um relatório em PDF.

## 9. Limitação conhecida
O login é simplificado, por perfil e **sem senha**. O servidor não comprova a identidade de quem acessa, por isso o sistema não deve ser usado em produção.

## 10. Equipe
- [@ArthurCoding](https://github.com/ArthurCoding): criação e organização do repositório
- [@wellington0812](https://github.com/wellington0812): front-end
- [@PpedroAugusto](https://github.com/PpedroAugusto): scripts do banco de dados
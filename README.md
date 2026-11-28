<h1 align="center">Alex Amaro Som & Luz</h1>
<h3 align="center">Sistema de Gestão de Pedidos para empresa de sonorização e iluminação de eventos</h3>
 
<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white" alt="MariaDB"/>
  <img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white" alt="Figma"/>
  <img src="https://img.shields.io/badge/XAMPP-FB7A24?style=for-the-badge&logo=xampp&logoColor=white" alt="XAMPP"/>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/status-front--end%20conclu%C3%ADdo-brightgreen" alt="Status"/>
  <img src="https://img.shields.io/badge/FATEC-Campinas-red" alt="FATEC Campinas"/>
  <img src="https://img.shields.io/badge/Projeto%20Integrador-II-blue" alt="Projeto Integrador"/>
</p>

## 📖 Sobre o projeto
 
Projeto desenvolvido na disciplina de **Projeto Integrador I** do curso de **Análise e Desenvolvimento de Sistemas** da **FATEC Campinas**, em parceria com a **Alex Amaro Som & Luz**, empresa com **40 anos de mercado** (20 formalizada) que atua com som, iluminação, painéis de LED, geradores, estruturas de palco/tendas e locação de equipamentos de terceiros para shows, aniversários, casamentos e eventos corporativos.
 
O objetivo foi aplicar, em um **contexto real**, técnicas de levantamento e especificação de requisitos, modelagem de sistemas, prototipagem, desenvolvimento front-end, modelagem de banco de dados e segurança da informação (LGPD).  

## 🎯 O problema
 
Hoje, o atendimento da empresa acontece por telefone, WhatsApp, e-mail e redes sociais, e a captação de clientes depende principalmente de indicações. Isso gera dois problemas principais:
 
- **Clientes sem clareza do que podem contratar**, o que leva a pedidos incompletos, falta de equipamentos no evento e insatisfação dos dois lados.
- **Alcance limitado**: a divulgação do portfólio acontece somente pelo Instagram, o qual não mostra toda a gama de produtos disponíveis.

## 💡 A solução
 
Um sistema web em que o **cliente** explora o catálogo, monta seu pedido e acompanha a solicitação, enquanto a **equipe da empresa** gerencia pedidos, agenda e equipamentos em uma área restrita.

## Perfis de usuário
 
| Perfil | O que faz no sistema |
| --- | --- |
| **Cliente** | Explora catálogo e pacotes, monta o carrinho, solicita, altera e cancela agendamentos, conversa com o chatbot |
| **Colaborador** | Consulta pedidos e os equipamentos necessários para preparar cada evento (sem acesso a dados de contato do cliente) |
| **Administrador** | Vê pedidos completos com dados do cliente, aceita ou recusa solicitações, gerencia equipamentos, pacotes e acessos |

## ✨ Funcionalidades
 
- **Catálogo de equipamentos** com descrição concisa de cada item
- **Pacotes por tipo de evento**, com filtro e lista dos itens inclusos
- **Sugestões automáticas** de equipamentos conforme o tipo de festa
- **Carrinho** para itens avulsos, com campo de observações (cor, tipo, marca…)
- **Solicitação de agendamento** com resumo do pedido antes de finalizar
- **Alteração de equipamentos** até uma data limite
- **Cancelamento** com leitura obrigatória da política de cancelamento
- **Chatbot** para dúvidas, com encaminhamento ao WhatsApp
- **Aceite ou recusa de pedidos** pelo administrador, com notificação ao cliente por e-mail e telefone (e alerta ao administrador em caso de falha no envio)
- **Controle de acesso por perfil** (cliente, colaborador, administrador)
- **Links para as redes sociais** da empresa
> Por regra de negócio, o sistema **não exibe preços**: valores são tratados com o cliente no fechamento do contrato.

## 🗂️ Engenharia de requisitos e modelagem
 
| Artefato | Quantidade |
| --- | :---: |
| Requisitos funcionais | 13 |
| Requisitos não funcionais | 10 |
| Histórias de usuário (3 perfis) | 11 |
| Casos de uso documentados | 24 |
| Testes de aceitação (Dado / Quando / Então) | 15 |
 
> Todos os itens possuem **matriz de rastreabilidade** ligando histórias de usuário aos requisitos, localizada em `docs\relatorios`.
 
## 🔒 Segurança e LGPD
 
O projeto inclui um plano inicial de segurança da informação alinhado à **LGPD (Lei nº 13.709/2018)**:
 
- **RBAC** com princípio do menor privilégio
- Política de senhas fortes, **2FA** para perfis administrativos e bloqueio após 5 tentativas incorretas
- **HTTPS/TLS 1.2+** em trânsito; dados de contato criptografados em repouso (AES-256) e senhas com hash + salt (bcrypt ou Argon2)
- **Logs de autenticação e de modificação** de dados, retidos por no mínimo 6 meses
- **Plano de resposta a incidentes** (detecção, contenção, análise e notificação à ANPD e aos titulares)
- Backups diários com teste mensal de restauração

## 🧱 Tecnologias e ferramentas
 
| Área | Ferramentas |
| --- | --- |
| Front-end | HTML, CSS, JavaScript |
| Banco de dados | MariaDB via XAMPP + phpMyAdmin |
| Modelagem | BrModelo (modelo ER), Draw.io e Lucidchart (UML) |
| Prototipagem | Figma |
| Versionamento | Git e GitHub |
 
## 📁 Organização do repositório
 
```text
.
├── docs/
│   ├── front-end/     # Protótipos de alta fidelidade + HTML, CSS e JavaScript
│   └── relatorios/    # Relatório técnico: contexto, requisitos, modelagem, testes e plano de segurança
└── README.md
```

## 📄 Documentação
 
O relatório técnico completo está em [`docs/relatorios/`](docs/relatorios/) e cobre:
 
1. **Contextualização e escopo**: visão da organização, problema e solução
2. **Requisitos e narrativa**: requisitos funcionais e não funcionais, histórias de usuário e rastreabilidade
3. **Modelagem, prototipagem e testes**: casos de uso, wireframes e testes de aceitação
4. **Front-end**: estrutura do projeto, HTML, CSS e JavaScript
5. **LGPD**: plano de segurança da informação
6. **Banco de dados**: prototipagem no XAMPP e modelo ER no BrModelo

## 💻 Veja nosso site

1. Localize a aba **About/Sobre** do repositório
2. Clique sobre o link do projeto
3. Ou acesse clicando [aqui](https://sistema-de-gestao-de-pedidos-para-alex-amaro-som-e-luz.netlify.app/)

## 🎲 Para executar o Banco de dados na sua máquina:
 
1. Inicie o **Apache** e o **MySQL/MariaDB** no XAMPP
2. Acesse o **phpMyAdmin** e importe o script SQL do projeto, localizado para baixar em `docs\relatorios\Banco de Dados`

## 📋 Status e próximos passos
 
- [x] Levantamento de requisitos, casos de uso e wireframes
- [x] Front-end (HTML, CSS e JavaScript)
- [x] Modelagem e prototipagem do banco de dados
- [x] Plano inicial de segurança e LGPD
- [ ] Integração entre front-end e banco de dados (back-end)
- [ ] Implantação do sistema

> **Fora do escopo desta versão:** integração com sistemas de pagamento e aplicativo mobile.

## 👩‍💻 Autoras do Projeto
 
| [<img src="https://github.com/skzmeow.png" width="90px"/><br/><sub><b>Stella Caum</b></sub>](https://github.com/skzmeow) | [<img src="https://github.com/isace2.png" width="90px"/><br/><sub><b>Isabely Coelho</b></sub>](https://github.com/isace2) | [<img src="https://github.com/m0ra1s.png" width="90px"/><br/><sub><b>Geiza Morais</b></sub>](https://github.com/m0ra1s) | [<img src="https://github.com/LivLins.png" width="90px"/><br/><sub><b>Ana Lívia Lins</b></sub>](https://github.com/LivLins) | [<img src="https://github.com/PIETRA_USER.png" width="90px"/><br/><sub><b>Pietra Tribiolli</b></sub>](https://github.com/PIETRA_USER) |
| :---: | :---: | :---: | :---: | :---: |

**Orientadores:** Prof. Tiago Jesus de Souza e Prof. Nelson Hideyoshi Koshoji <br>
**Instituição:** Faculdade de Tecnologia de Campinas (FATEC Campinas)
 
---
 
<p align="center">Projeto acadêmico desenvolvido em parceria com a <b>Alex Amaro Som & Luz</b></p>

# 🤖 Chatbot Inteligente para RH

Projeto desenvolvido durante uma imersão prática em Inteligência Artificial com o objetivo de otimizar o atendimento do setor de Recursos Humanos através da automação de processos.

O chatbot realiza uma triagem inicial das solicitações dos colaboradores utilizando IA, reduzindo o volume de demandas encaminhadas diretamente ao RH e tornando o atendimento mais eficiente.

---

## 📌 Objetivo

Desenvolver uma solução capaz de:

- Automatizar o primeiro atendimento do RH;
- Interpretar mensagens utilizando Inteligência Artificial;
- Direcionar solicitações de forma mais eficiente;
- Reduzir o tempo gasto com atendimentos repetitivos.

---

## 🚀 Tecnologias Utilizadas

- **n8n** — Automação dos fluxos do chatbot
- **Telegram Bot API** — Interface de comunicação com o usuário
- **Cohere API** — Modelo de Inteligência Artificial para interpretação e geração de respostas
- **Railway** — Hospedagem do banco de dados SQL
- **SQL** — Armazenamento de informações

---

## ⚙️ Funcionamento

1. O usuário envia uma mensagem pelo Telegram.
2. O n8n recebe essa mensagem e inicia o fluxo de automação.
3. A mensagem é enviada para a API da Cohere.
4. A IA interpreta a solicitação e gera uma resposta.
5. Quando necessário, informações são consultadas ou armazenadas no banco de dados hospedado no Railway.
6. O usuário recebe a resposta diretamente pelo Telegram.

---

## 📂 Estrutura do Projeto

```
.
├── workflows/
  └── workflow-httpRequest
  └── WorkFlow-Telegram

├── database/
│   └── schema.sql
├── docs/
│   └── arquitetura.png
└── README.md
```
## 📚 Aprendizados

Este foi meu primeiro projeto prático utilizando Inteligência Artificial integrada a ferramentas de automação.

Durante o desenvolvimento foi possível aprender sobre:

- Construção de fluxos no n8n;
- Integração entre APIs;
- Utilização de modelos de linguagem (LLMs);
- Comunicação via Telegram Bot;
- Persistência de dados em banco SQL;
- Organização de projetos voltados para automação.

---

## 👨‍💻 Autor

Desenvolvido por **Iasmin Vitória da Silva Santos** através da imersão: Agentes de IA - ALura

# Support AI

Assistente de suporte com inteligência artificial, em produção, desenvolvido para apoiar o atendimento de suporte técnico.

## O que é

O Support AI é um assistente que responde dúvidas de suporte a partir de uma base de conhecimento própria, usando IA generativa. Ele foi desenvolvido no contexto do meu trabalho como Analista de Suporte N1, para agilizar a resolução de chamados e padronizar orientações aos usuários.

## Funcionalidades

- Base de conhecimento própria para as respostas do assistente
- Envio de capturas de tela para análise junto à dúvida
- Fila de aprovação de aprendizado, para revisar novos conteúdos antes de entrarem na base
- Notificações
- Painel de administração

## Tecnologias

- Python
- Streamlit
- Groq (IA generativa)
- Pillow
- Requests

## Como rodar localmente

1. Clone o repositório e instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

2. Configure a chave da API do Groq em uma variável de ambiente (por exemplo, em um arquivo `.env`, que não deve ser versionado):

   ```bash
   GROQ_API_KEY=sua_chave_aqui
   ```

3. Inicie a aplicação:

   ```bash
   streamlit run app.py
   ```

## Observação

Este é um projeto desenvolvido no contexto do trabalho de suporte. Esta é a versão pública do código, sem dados internos da empresa.

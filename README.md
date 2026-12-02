# Classificador de Avaliações com IA

Programa em Python que usa a API do Gemini para classificar avaliações
de clientes de restaurantes de delivery e guardar os resultados em um banco de dados.   

## O que ele faz

1. Recebe uma lista de avaliações de clientes.
2. Envia cada avaliação ao Gemini, que devolve em JSON o **sentimento**
   (positivo, negativo ou misto), o **tema** (comida, entrega, atendimento,
   preço ou outro) e um **resumo** de uma frase.
3. Valida a resposta da IA e tenta de novo em caso de erro temporário (503/429).
4. Salva cada resultado em um banco SQLite, assim que ele chega.
5. Pula avaliações que já foram classificadas, então o programa pode ser
   retomado depois de uma falha.
6. Mostra com SQL quais temas geram mais reclamações.

## Tecnologias

Python, API do Gemini (`google-genai`), SQLite, SQL, `python-dotenv`, Git/GitHub.

## Como rodar

1. Clone o repositório:
   ```
   git clone https://github.com/Laura-AndradeWeb/classificador-avaliacoes
   cd classificador-avaliacoes
   ```
2. Instale as bibliotecas:
   ```
   pip install google-genai python-dotenv
   ```
3. Crie uma chave de API gratuita no Google AI Studio.
4. Crie um arquivo `.env` na pasta do projeto com:
   ```
   GEMINI_API_KEY=sua_chave_aqui
   ```
5. No `classificador.py`, ajuste a variável `MODELO` para um modelo Gemini
   disponível na sua conta.
6. Execute:
   ```
   python classificador.py
   ```

## O que aprendi

- A IA pode errar o formato mesmo com JSON pedido, então valido e normalizo a resposta.
- Erros 503 são temporários: usei tentativas automáticas e salvo cada resultado no SQLite para poder retomar.
- Chaves de API ficam no `.env` e nunca no código ou no GitHub.
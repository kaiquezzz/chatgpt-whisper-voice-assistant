# Assistente de Voz com ChatGPT, Whisper e gTTS

## 📌 Descrição do Projeto

Este projeto foi desenvolvido como parte do desafio da DIO com o objetivo de explorar a integração entre Inteligência Artificial, reconhecimento de voz e síntese de fala.

A solução utiliza:

* Whisper (OpenAI) para transcrição de áudio (Speech-to-Text);
* ChatGPT para processamento das perguntas e geração de respostas;
* Google Text-to-Speech (gTTS) para converter texto em voz (Text-to-Speech).

O sistema é capaz de receber perguntas por voz, compreender o conteúdo falado e responder ao usuário utilizando voz sintetizada.

---

## 🎯 Objetivos

* Aplicar conceitos de IA generativa.
* Utilizar APIs para processamento de linguagem natural.
* Trabalhar com reconhecimento e síntese de voz.
* Desenvolver aplicações multimodais.
* Explorar integrações entre diferentes serviços de IA.

---

## 🛠 Tecnologias Utilizadas

* Python
* OpenAI API
* Whisper
* ChatGPT
* gTTS
* Google Colab

---

## 📂 Estrutura do Projeto

```text
projeto/
│
├── audio/
├── output/
├── main.py
├── requirements.txt
└── README.md
```

---

## 🚀 Funcionamento

### 1. Captura do áudio

O usuário grava ou envia um arquivo de áudio contendo uma pergunta.

### 2. Transcrição

O Whisper converte a fala em texto.

### 3. Processamento

O texto é enviado ao ChatGPT para geração da resposta.

### 4. Síntese de voz

A resposta é convertida para áudio utilizando gTTS.

### 5. Retorno ao usuário

O usuário recebe a resposta em formato de voz.

---

## 💡 Exemplo de Uso

### Entrada

"Qual é a capital do Brasil?"

### Processamento

Whisper → ChatGPT → gTTS

### Saída

"A capital do Brasil é Brasília."

---

## 📚 Aprendizados

Durante o desenvolvimento deste projeto foi possível compreender:

* Funcionamento do Speech-to-Text;
* Funcionamento do Text-to-Speech;
* Integração de APIs de IA;
* Processamento de linguagem natural;
* Aplicações multimodais utilizando voz.

---

## 🔗 Referências

### Artigo

Conversando Por Voz Com o ChatGPT Utilizando Whisper (OpenAI) e Python

### Código-fonte

https://bit.ly/41XfKaM

### Live DIO

https://bit.ly/44e9Nrw

---

## 🎓 Conclusão

A combinação do Whisper, ChatGPT e gTTS demonstra o potencial das tecnologias de Inteligência Artificial para criar sistemas interativos e acessíveis. A integração dessas ferramentas permite desenvolver assistentes virtuais capazes de compreender e responder aos usuários por voz de forma natural e eficiente.

---

## 👨‍💻 Autor

Projeto desenvolvido por Kaique durante os desafios práticos da DIO.

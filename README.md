# 🚀 Projeto NLP com Transformers Pipeline

Este projeto demonstra como utilizar **pipelines da biblioteca 🤗 Transformers** para tarefas de **Processamento de Linguagem Natural (NLP)**, como análise de sentimentos, classificação de texto, tradução, sumarização e muito mais.

---

## 📦 1. Preparando o Ambiente

### 🐍 Criar o ambiente virtual
Crie e ative um ambiente virtual para manter as dependências isoladas.

#### **Windows**
```bash
python -m venv .venv
.venv\Scripts\activate
```

## ⚙️ 2. Instalar as Dependências

Instale as bibliotecas necessárias:

#### **Windows**
```bash
pip install transformers torch
```

### 💡 Observação:

Se preferir usar TensorFlow em vez de PyTorch, troque o torch por tensorflow.

## 🧠 3. Usando o Pipeline do Transformers

A função pipeline() oferece uma interface simples para várias tarefas de NLP sem precisar lidar diretamente com modelos ou tokenizers.

### Exemplo: Análise de Sentimentos

```bash
from transformers import pipeline

analisador = pipeline("sentiment-analysis")

resultado = analisador("O ChatGPT é incrível!")
print(resultado)
```
### Saída esperada:

```bash
[{'label': 'POSITIVE', 'score': 0.9998}]
```

## 💾 4. Estrutura Sugerida do Projeto

```bash
meu_projeto/
│
├── .venv/                  # Ambiente virtual
├── src/
│   ├── main.py             # Código principal usando o pipeline
│   └── utils.py            # Funções auxiliares (opcional)
├── requirements.txt        # Dependências
└── README.md               # Este arquivo
```
## 📋 5. Salvando Dependências

Para salvar as bibliotecas instaladas:

```bash
pip freeze > requirements.txt
```
E, para restaurá-las em outro ambiente:

```bash
pip install -r requirements.txt
```
## 🧩 6. Dicas Extras

* Consulte https://huggingface.co/models para explorar milhares de modelos disponíveis.

* Use pipeline(task, model="nome_do_modelo") para definir modelos específicos.

* Se estiver usando GPU, certifique-se de instalar o PyTorch com CUDA.

## 🧑‍💻 Autor

André Luiz dos S. Cruz
📧 andre2kluiz@gmail.com
🔗 https://huggingface.co






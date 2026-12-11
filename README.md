# 🚀 Sales AI CRM

Sistema CRM com Inteligência Artificial desenvolvido em Streamlit.

## 📌 Funcionalidades

✅ Gestão de Leads

✅ Lead Scoring

✅ CRM Visual

✅ Dashboard Comercial

✅ Geração de Propostas

✅ Integração com IA (OpenAI)

---

## 🖥️ Tecnologias

- Python
- Streamlit
- SQLite
- Pandas
- OpenAI API

---

## 📂 Estrutura

```text
sales-ai/
│
├── app.py
├── database.py
├── openai_service.py
├── README.md
│
├── pages/
│   ├── 1_Chat_Vendas.py
│   ├── 2_Proposta.py
│   ├── 3_Lead_Scoring.py
│   ├── 4_CRM.py
│   └── 5_Dashboard.py
│
└── sales.db
```

---

## ⚙️ Instalação

Clone o projeto:

```bash
git clone https://github.com/Maristelacosta-jpg/sales-ai-crm.git
```

Entre na pasta:

```bash
cd sales-ai-crm
```

Crie o ambiente virtual:

```bash
python -m venv venv
```

Ative o ambiente:

Windows:

```bash
venv\Scripts\activate
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

Execute:

```bash
streamlit run app.py
```

---

## 📊 CRM

O CRM permite:

- Cadastro de leads
- Visualização de leads
- Exclusão de leads
- Classificação por score
- Busca de clientes

---

## 📈 Dashboard

O Dashboard exibe:

- Total de Leads
- Score Médio
- Melhor Lead
- Indicadores comerciais

---

## 🔐 Configuração OpenAI

Crie um arquivo `.env`:

```env
OPENAI_API_KEY=sua_chave_aqui
```

---

## 👩‍💻 Desenvolvido por

**Maristela Costa**

LinkedIn: https://linkedin.com

GitHub: https://github.com/Maristelacosta-jpg

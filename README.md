# 💰 FinIA — Agente Financeiro com Inteligência Artificial

> Desafio DIO · Trilha "Construa seu Assistente Virtual com Inteligência Artificial"

[![React](https://img.shields.io/badge/React-18-blue)](https://react.dev)
[![Claude API](https://img.shields.io/badge/LLM-Claude%20Sonnet%204-green)](https://anthropic.com)
[![DIO](https://img.shields.io/badge/DIO-Lab-orange)](https://dio.me)

---

## 🎯 Sobre o Projeto

A **FinIA** é um agente financeiro virtual baseado em IA Generativa que resolve um problema real: **a falta de orientação financeira personalizada e acessível para a maioria dos brasileiros**.

Milhões de pessoas têm dinheiro parado na poupança ou não sabem onde investir por falta de orientação. A FinIA democratiza a consultoria financeira — disponível 24/7, sem custo de assessor, com respostas seguras e personalizadas.

---

## 🚀 Funcionalidades

- 💬 **Chat interativo** com IA generativa (Claude Sonnet)
- 👤 **Perfil do investidor** personalizado com carteira e metas
- 📊 **Métricas em tempo real** de qualidade das respostas
- 🛡️ **Anti-alucinação** com base de conhecimento fechada
- 🎯 **Sugestões rápidas** contextualizadas ao perfil do cliente
- 📋 **Pitch estruturado** para apresentação do projeto

---

## 🏗️ Arquitetura

```
finia-agente-financeiro/
├── src/
│   └── App.jsx              # Componente principal (React + Claude API)
├── docs/
│   ├── 01-documentacao-agente.md
│   ├── 02-base-conhecimento.md
│   ├── 03-prompts.md
│   ├── 04-metricas.md
│   └── 05-pitch.md
├── data/
│   ├── perfil_investidor.json
│   ├── produtos_financeiros.json
│   └── transacoes.json
└── README.md
```

---

## ⚙️ Como Executar

### Pré-requisitos
- Node.js 18+
- Chave de API da Anthropic (claude.ai/settings)

### Instalação

```bash
# Clone o repositório
git clone https://github.com/SEU_USUARIO/finia-agente-financeiro.git
cd finia-agente-financeiro

# Instale as dependências
npm install

# Execute
npm run dev
```

> O arquivo `src/App.jsx` usa o endpoint da Anthropic diretamente. Em produção, mova a chamada de API para um backend para proteger sua chave.

---

## 🛡️ Segurança e Confiabilidade

| Mecanismo | Descrição |
|-----------|-----------|
| Base fechada | Respostas ancoradas em dados validados do cliente |
| System prompt | Regras explícitas proibindo invenção de dados financeiros |
| Aviso CVM | Alerta automático sobre limitações regulatórias |
| Edge cases | Tratamento de perguntas fora do escopo e tentativas de bypass |
| Métricas | Taxa de segurança, precisão e coerência monitoradas em tempo real |

---

## 📊 Métricas de Avaliação

- **Taxa de segurança**: % de respostas sem alucinações detectadas
- **Precisão**: % de respostas com dados concretos e verificáveis  
- **Coerência**: % de respostas compatíveis com o perfil do cliente

---

## 🎤 Pitch

**Problema**: Brasileiros sem acesso a consultoria financeira personalizada.  
**Solução**: Agente IA com base de conhecimento fechada e personalização real.  
**Diferencial**: Opera em contexto validado — não alucina taxas nem inventa produtos.  
**Inspiração**: BIA (Bradesco), Inteligência de Investimentos Itaú — mas acessível a todos.

---

## 👨‍💻 Desenvolvido por

Projeto desenvolvido como entrega do **Lab DIO: Construa seu Assistente Virtual com IA**.

---

*⚠️ Este projeto é educacional. Não constitui recomendação de investimento regulamentada pela CVM.*

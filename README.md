# Sistema Identificador iGreen

Sistema de triagem em equipe para contas da Conexão Green (iGreen Energy): identifica os itens que passam e os que não passam antes do cadastro, seguindo o Guia de Validação de Contas.

**Equipe:** Guilherme, Arthur, Luan e Luddy.

## Como funciona

1. Selecione o operador e preencha os dados de conferência da conta (distribuidora, tipo de ligação, histórico de consumo em kWh, grupo/classe, benefícios, ICMS, débito e documentos).
2. O sistema calcula a **média líquida**: média bruta do histórico menos o custo de disponibilidade da ligação (30 kWh monofásica, 50 bifásica, 100 trifásica). Na regra geral, precisa sobrar 100 kWh/mês — média de 130, 150 ou 200 kWh conforme a ligação. O mínimo exato varia por região e é confirmado na análise.
3. O resultado mostra o veredito (**Passa na pré-validação**, **Não passa**, **Pendência** ou **Incerto**), a conta detalhada, a conferência item a item com os motivos, o próximo passo e textos prontos para copiar (resumo da equipe, mensagem ao cliente e checklist).

Pré-validação não é aprovação final: quem aprova é a análise da iGreen com a distribuidora.

## Privacidade

O formulário não pede nome completo, CPF, endereço, código de instalação nem foto de documento. O registro compartilhado da equipe é o resumo copiado para o WhatsApp.

## Publicação no Cloudflare Pages

Site estático, sem build: `index.html` na raiz.

- Pages → Create project → Connect to Git → este repositório → branch `main` → build command vazio → output directory `/`.
- Cada commit na `main` republica automaticamente.

## Versões

- **v1** — triagem manual completa, configuração por distribuidora (regra geral, aguardando tabela) e referência rápida 130/150/200.
- **v2 (em construção)** — leitura de documentos (JPEG, PNG, PDF e outros) com OCR no navegador, extração revisável dos campos da conta e vereditos no formato "Não passa, porque..." com os motivos.

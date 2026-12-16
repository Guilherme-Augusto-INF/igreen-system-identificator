# Sistema Identificador iGreen

Sistema de triagem em equipe para contas da Conexão Green (iGreen Energy): identifica os itens que passam e os que não passam antes do cadastro, seguindo o Guia de Validação de Contas.

**Equipe:** Guilherme, Arthur, Luan e Luddy.

## Como funciona

1. Selecione o operador e envie as fotos da conta (câmera, seleção ou arrastar e soltar — JPEG, PNG, WebP, PDF e outros). O sistema lê os documentos no navegador, preenche os campos automaticamente com selo de confiança e pede confirmação de 1 toque só no que ficar duvidoso. O preenchimento manual continua disponível como correção.
2. O sistema calcula a **média líquida**: média bruta do histórico menos o custo de disponibilidade da ligação (30 kWh monofásica, 50 bifásica, 100 trifásica). Na regra geral, precisa sobrar 100 kWh/mês — média de 130, 150 ou 200 kWh conforme a ligação. O mínimo exato varia por região e é confirmado na análise.
3. O resultado mostra o veredito (**Passa na pré-validação**, **Não passa**, **Pendência** ou **Incerto**), a conta detalhada, a conferência item a item com os motivos, o próximo passo e textos prontos para copiar (resumo da equipe, mensagem ao cliente e checklist).

Pré-validação não é aprovação final: quem aprova é a análise da iGreen com a distribuidora.

## Privacidade

Os documentos são lidos só no aparelho e não saem dele. Durante a validação, o painel "Dados do cliente" mostra nome do titular, endereço/cidade, código de instalação e número da fatura para conferência; ao clicar em "Concluir validação e apagar dados", documentos, texto lido, painel e campos são apagados e restam só os textos anonimizados para copiar. CPF/CNPJ ficam sempre mascarados, o código de barras aparece só com os últimos 4 dígitos, e nenhum dado pessoal entra nos resumos. Documento pessoal só marca presença e legibilidade, sem leitura de dados pessoais. O registro compartilhado da equipe é o resumo copiado para o WhatsApp.

## Publicação no Cloudflare Pages

Site estático, sem build: `index.html` na raiz.

- Pages → Create project → Connect to Git → este repositório → branch `main` → build command vazio → output directory `/`.
- Cada commit na `main` republica automaticamente.

## Versões

- **v1** — triagem manual completa, configuração por distribuidora (regra geral, aguardando tabela) e referência rápida 130/150/200.
- **v2** — identificação só pelas fotos: leitura de documentos (JPEG, PNG, PDF e outros) com OCR no navegador, autocomplete pela imagem com selo de confiança, fusão de várias fotos, pedido de refoto do bloco que falta e vereditos no formato "Não passa, porque..." com os motivos. Bibliotecas de OCR/PDF carregam por CDN na primeira abertura (precisa de internet); sem CDN, o sistema avisa e mantém o formulário manual.

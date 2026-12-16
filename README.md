# Sistema Identificador iGreen

Sistema de triagem em equipe para contas da Conexão Green (iGreen Energy): identifica os itens que passam e os que não passam antes do cadastro, seguindo o Guia de Validação de Contas.

**Equipe:** operadores de cadastro selecionáveis no próprio sistema.

## Como funciona

1. Selecione o operador e envie as fotos da conta (câmera, seleção ou arrastar e soltar — JPEG, PNG, WebP, PDF e outros). O sistema lê os documentos no navegador, preenche os campos automaticamente com selo de confiança e pede confirmação de 1 toque só no que ficar duvidoso. O preenchimento manual continua disponível como correção.
2. O sistema calcula a **média líquida**: média bruta do histórico menos o custo de disponibilidade da ligação (30 kWh monofásica, 50 bifásica, 100 trifásica). Na regra geral, precisa sobrar 100 kWh/mês — média de 130, 150 ou 200 kWh conforme a ligação. O mínimo exato varia por região e é confirmado na análise.
3. O resultado mostra o veredito (**Passa na pré-validação**, **Não passa**, **Pendência** ou **Incerto**), a conta detalhada, a conferência item a item com os motivos, o próximo passo e textos prontos para copiar (resumo da equipe, mensagem ao cliente e checklist).

Pré-validação não é aprovação final: quem aprova é a análise da iGreen com a distribuidora.

## Privacidade

Os documentos são lidos só no aparelho e não saem dele. Durante a validação, o painel "Dados do cliente" mostra nome do titular, endereço/cidade, código de instalação e número da fatura para conferência; ao clicar em "Concluir validação e apagar dados", documentos, texto lido, painel e campos são apagados e restam só os textos anonimizados para copiar. CPF/CNPJ ficam sempre mascarados, o código de barras aparece só com os últimos 4 dígitos, e nenhum dado pessoal entra nos resumos. Documento pessoal só marca presença e legibilidade, sem leitura de dados pessoais. O registro compartilhado da equipe é o resumo copiado para o grupo da equipe.

## Publicação no Cloudflare Pages

Site estático, sem build: `index.html` na raiz.

- Pages → Create project → Connect to Git → este repositório → branch `main` → build command vazio → output directory `/`.
- Cada commit na `main` republica automaticamente.

## Versões

- **v1** — triagem manual completa, configuração por distribuidora (regra geral, aguardando tabela) e referência rápida 130/150/200.
- **v2** — identificação só pelas fotos: leitura de documentos (JPEG, PNG, PDF e outros) com OCR no navegador, autocomplete pela imagem com selo de confiança, fusão de várias fotos, pedido de refoto do bloco que falta e vereditos no formato "Não passa, porque..." com os motivos. Bibliotecas de OCR/PDF carregam por CDN na primeira abertura (precisa de internet); sem CDN, o sistema avisa e mantém o formulário manual.
- **v3** — dados do cliente visíveis só durante a validação (painel de conferência com CPF/CNPJ sempre mascarados) e apagados ao concluir, restando apenas os textos anonimizados.
- **v4** — leitura robusta para fotos ruins: classificação por sinais fracos acumulados ("conta provável" entra na extração em vez de ser descartada) com botão "É uma conta de luz" para forçar a leitura; ensemble de tentativas de OCR com votação por campo (a confiança do campo vem da concordância entre tentativas); OCR guiado por região e por campo, com passes específicos de dígitos e de meses; inferências cruzadas sempre marcadas para confirmação (ligação pelo custo de disponibilidade faturado, consumo pelos itens da fatura, correção de dígito só quando a soma fecha); padrões das faturas CPFL no formato DANF3E, incluindo detecção de Desconto Social e leitura do histórico de consumo em gráfico de barras; tratamento de foto comprimida, sombra, reflexo, foto de tela, folha inclinada ou cortada. Nos testes sintéticos em escada de degradação (N1–N7, do arquivo comprimido à foto cortada), o veredito saiu correto em todos os níveis. A privacidade da v3 está mantida: leitura só no aparelho, dados do cliente apenas durante a validação e apagados ao concluir.
- **v5** — PDFs de fatura no formato DANF3E e documentos digitais: quando o PDF tem camada de texto mas o histórico de consumo está fora dela (gráfico), a página é renderizada e o gráfico passa por OCR; o histórico é pareado mês a mês (kWh × dias) com conferência cruzada entre TUSD, TE e a tabela do medidor. Itens de cobrança do mês anterior ("Conta Mês Anterior") e de parcelamento ("Parcela Art. 321/323") geram **Pendência** citando o item encontrado; juros e multa faturados sozinhos apenas sinalizam atraso já faturado, sem travar. CNH e RG em formato digital contam só como presença do documento, sem leitura de dados pessoais, e a página institucional final das faturas CPFL é ignorada na leitura. A privacidade segue a mesma: tudo no aparelho, dados do cliente só durante a validação e apagados ao concluir.
- **v6** — identificação reforçada dos dados de conferência e motor de descontos: nome do titular, código da UC e número da fatura passam por votação entre os blocos da fatura (cabeçalho, bloco do titular e dados da nota) e por passes dedicados de OCR (números da UC e da fatura com leitura focada em dígitos; fatura também pela chave de acesso de 44 dígitos quando presente). Entra um motor de descontos configurável: cada desconto identificado na conta reprova de imediato, salvo quando tiver critério de exceção cadastrado — sem critério, reprova na hora; critério atendido não reprova, e critério que não dá para conferir na conta vira **Incerto** para confirmação. Tarifa Social e Desconto Social já vêm ativos. O cabeçalho genérico da Lei 10.438, sozinho, não reprova (ele aparece em toda fatura eletrônica): o que reprova é a assinatura do benefício na classificação, nos itens ou em aviso da fatura. A privacidade segue a mesma das versões anteriores.

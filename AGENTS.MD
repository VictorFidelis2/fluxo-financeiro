# Contexto do Projeto: Fluxo Financeiro

## Stack e Arquitetura
- Aplicação web front-end conectada ao Firebase Realtime Database (`fluxo-financeiro`).
- Não alterar chaves de configuração do Firebase nem quebrar a autenticação existente por UID.

## Regras de Negócio Críticas
- **Cartões gerenciados:** Inter, Nubank, Sam's Club e Mercado Pago.
- **Responsabilidade:** Cada lançamento distingue despesas pessoais (`Eu` / `Meu`) de despesas compartilhadas (`Vocês`). Manter compatibilidade com registros antigos no banco.
- **Visões de tempo:** Preservar a alternância entre visualização por **ciclo de faturamento** (respeitando dia de fechamento de cada cartão) e **mês calendário**.

## Fluxo de Trabalho Obrigatório
1. Sempre gerar um **plano de implementação** antes de editar arquivos.
2. Nunca apagar ou sobrescrever nós inteiros do Realtime Database; usar atualizações pontuais.
3. Validar visualmente no navegador embutido após qualquer mudança de interface ou cálculo.

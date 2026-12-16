# Central de Devoluções · GRF Distribuição

Painel de controle e gestão das devoluções, da ocorrência à NFD (RJ, EMP 2 + EMP 5).

- Página estática publicada no GitHub Pages (`index.html`).
- Os dados vêm do Sankhya, importados diariamente para o Supabase (schema `devolucao`), e são lidos por uma função só de leitura (`central-dados`).
- O acesso é pelo link completo, que leva a chave `?k=`. A chave **não** fica neste repositório; sem ela a página não mostra dados.
- Para trocar a chave: atualizar o segredo `central_leitura_token` no vault do Supabase e enviar o novo link.

Bibliotecas e fontes (em `assets/`): [d3](https://d3js.org) 7.9.0 (ISC), Inter e Source Serif 4 (SIL Open Font License).

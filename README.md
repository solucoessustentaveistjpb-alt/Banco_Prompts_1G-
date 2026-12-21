# Banco de Prompts TJPB 1º Grau

Site estático de página única para o gabinete do 1º Grau do Tribunal de Justiça da Paraíba. Reúne modelos de prompts para despachos, decisões, sentenças e auditoria, com leitura local de autos em PDF, DOCX ou TXT e minuta assistida pelo Google Gemini.

**Site publicado:** https://solucoessustentaveistjpb-alt.github.io/Banco_Prompts_1G-/

## Funcionalidades

- Catálogo geral com 101 prompts, filtrável por categoria (despachos, decisões, sentenças e auditoria) e por etiquetas de tema.
- Central JEC e JECRIM com 101 prompts, busca e filtros por tipo de ato e por parte do acervo.
- Busca no catálogo por tema, ação ou norma (`Ctrl+K`).
- Cópia do prompt, visualização editável e envio do modelo ao Gabinete IA.
- Importação de autos em PDF, DOCX ou TXT, com extração de texto no próprio navegador.
- Gabinete IA: tipo de ato, diretriz do dispositivo, parâmetros da unidade e geração de minuta com Gemini (`gemini-2.5-flash`, com tentativa em `gemini-1.5-flash`).
- Cofre da chave da API Gemini de cada usuário, com teste de conexão.
- Cópia da minuta gerada, download em `.TXT` e exportação do prompt para o Minuta IA TJPB (cópia para a área de transferência e abertura da página de login).
- Resumo da Resolução CNJ nº 615/2025, alerta de anonimização e gráficos da composição do acervo.
- Identificação pelo primeiro nome na abertura do painel e atalhos para Minuta IA, Google Gemini e normas do CNJ.

A IA é ferramenta de apoio. A conferência dos fatos, a fundamentação e a decisão permanecem com o magistrado. Não insira nomes, documentos ou outros dados identificáveis nos prompts; use marcadores como `[AUTOR]` e `[RÉU]`.

## Como usar

1. Abra o site publicado e informe o primeiro nome para entrar no painel.
2. Pesquise ou filtre um modelo no catálogo geral ou na central JEC e JECRIM.
3. Copie o prompt ou carregue-o no Gabinete IA. Se quiser, importe os autos e confira o texto extraído antes de montar o comando.
4. Para gerar a minuta no próprio site, abra **Chave**, cole a sua chave da API Gemini, salve e use **Testar Conexão**. Em seguida, clique em **Minutar com Gemini**.
5. Copie a minuta, baixe o arquivo `.TXT` ou exporte o prompt ao Minuta IA.

A chave da API não vem no repositório. Cada pessoa usa a própria chave.

## Dados salvos, backup e exportação

O site não usa servidor próprio nem `IndexedDB`. No `localStorage` do navegador ficam apenas:

- a chave da API Gemini (`tjpb_custom_api_key` e `tjpb_chave_ativa`);
- o primeiro nome informado na abertura (`tjpb_nome_servidor`);
- a preferência de tema claro ou escuro (`tjpb_theme`), aplicada conforme o valor salvo ou o tema do sistema.

Não há tela de backup nem de restauração desses dados. Limpar os dados do site no navegador apaga a chave, o nome e o tema. O contador de cópias vale só para a sessão atual.

A importação de PDF, DOCX ou TXT serve para extrair o texto dos autos na memória do navegador. A exportação disponível é o download da minuta gerada em `.TXT` e a cópia do prompt para uso no Minuta IA.

## Estrutura de arquivos

| Arquivo | Função |
| --- | --- |
| `index.html` | Página única com interface, catálogo de prompts e scripts |
| `README.md` | Documentação do repositório |
| `.nojekyll` | Evita o processamento Jekyll no GitHub Pages |
| `.github/workflows/static.yml` | Publica o conteúdo estático no GitHub Pages |

A página carrega Tailwind CSS, Font Awesome, Chart.js, PDF.js e Mammoth.js por CDN. Não há etapa de build.

## Como atualizar

1. Altere os arquivos necessários em um branch.
2. Abra um Pull Request para a `main` e faça a mesclagem após a revisão.
3. O workflow em `.github/workflows/static.yml` publica o conteúdo da `main` no GitHub Pages.

Alterações mescladas na `main` atualizam o site em https://solucoessustentaveistjpb-alt.github.io/Banco_Prompts_1G-/.

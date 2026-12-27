# Histórico de versões

## 0.5.0 (beta)

### Segurança
- A limpeza remove somente os arquivos listados na análise que não mudaram desde então.
- Temporários com menos de 24 horas são preservados.
- Sistema, programas e pastas pessoais são bloqueados; junctions não são seguidas.
- Itens que não cabem na Lixeira ficam onde estão, em vez de serem apagados em definitivo.
- A Lixeira vem desmarcada e não é esvaziada se mudou depois da análise.
- Ferramentas do Windows são chamadas pelo caminho completo.

### Novidades
- Detalhes do que será limpo em cada categoria, progresso real e resultado por categoria.
- Em duplicados, escolha de qual cópia manter, abertura do local e seleção em massa.
- Tema claro e escuro, ícone, tela "Sobre" e nomes para leitores de tela.
- Instalador e versão portátil.
- Licença proprietária e avisos de componentes de terceiros, visíveis em "Sobre".

### Correções
- A análise do repositório de componentes (WinSxS) passa a ler a quantidade de pacotes informada pelo DISM.
- Caches aninhados não são mais contados duas vezes.
- Interromper a limpeza mantém o total já liberado; o DISM não é encerrado no meio.
- Músicas baixadas do Spotify, dados offline de sites e a pasta Prefetch não são mais limpos.

### Plataforma
- .NET 10 LTS, somente x64.

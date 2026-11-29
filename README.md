🍕 Napp's Pizza · Estoque e controle de compras

Sistema web de controle de estoque e compras para pizzarias de pequeno porte. Mostra o que precisa ser reposto, quanto a próxima compra vai custar e compara o valor previsto com o valor pago.

🔗 Acesse o app: [COLE AQUI O LINK DO NETLIFY]

Projeto desenvolvido no Desafio de 30 dias, com final na Universidade de Mogi das Cruzes (UMC), em novembro de 2026.

O problema

Em muitas pizzarias pequenas, o estoque é controlado no caderno ou de cabeça. Isso gera falta de insumos durante o expediente, compras sem planejamento e nenhum histórico de preços.

Funcionalidades
Valor previsto da próxima compra, calculado automaticamente
Classificação dos insumos por urgência: Crítico, Alerta e Ok
Filtros por fornecedor e por itens a comprar
Lista de compras separada por fornecedor, pronta para colar no WhatsApp
Registro de compras com quantidade, valor pago e local
Histórico com comparação entre previsto e gasto real
Exportação para Excel (3 abas) e relatório em .txt
Salvamento automático, sem botão de salvar
Layout responsivo: no celular, a tabela vira uma lista de fichas
Tecnologias
HTML5, CSS3 (Grid e media queries) e JavaScript, em um único arquivo
Web Storage (localStorage) para persistência local
Clipboard API para a cópia da lista
ExcelJS 4.4.0 para gerar a planilha
Sem dependências de build e sem servidor
Como rodar

Não precisa instalar nada:

Baixe o arquivo index.html
Abra no navegador (Chrome, Edge, Firefox ou Safari)

Para exportar o Excel é preciso estar conectado à internet, porque a biblioteca ExcelJS é carregada por CDN.

Regras de negócio
Quantidade a comprar: max(0, mínimo − atual), arredondada em 3 casas decimais
Status: Crítico quando o estoque é zero, Alerta quando está abaixo do mínimo e Ok nos demais casos
Variação: diferença entre o valor pago e o previsto, em reais e em percentual
Testes

O MVP foi validado com 21 casos de teste automatizados de ponta a ponta (Playwright + Chromium), cobrindo cadastro, ajuste de estoque, filtros, lista para WhatsApp, registro de compra, histórico, exportações, persistência e responsividade.

Limitações conhecidas
Os dados ficam salvos no navegador do aparelho em que foram digitados
Não há login nem controle de acesso por usuário# projeto-estoque-pizzaria

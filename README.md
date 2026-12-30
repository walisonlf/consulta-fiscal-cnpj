# Consulta Fiscal CNPJ

Aplicação estática independente para GitHub Pages. Não depende nem altera o site WLF Soluções Fiscais.

## Ativar GitHub Pages
1. Abra Settings > Pages neste repositório.
2. Em Build and deployment, selecione Deploy from a branch.
3. Escolha branch main e pasta /(root), depois Save.
4. Aguarde a publicação em https://walisonlf.github.io/consulta-fiscal-cnpj/

## Uso
- Importe XLSX/CSV com uma coluna CNPJ ou cole os CNPJs.
- Para consulta individual, use "Consultar próximo CNPJ". A BrasilAPI é gratuita, mas não garante volume ilimitado.
- Para lotes grandes, carregue o CSV Simples da base pública mensal da Receita Federal na aba Base Receita. O cruzamento é feito localmente pelo CNPJ básico.
- Exporte os resultados em Excel ou CSV.

## Observações
Os dados públicos são periódicos e não equivalem a confirmação em tempo real. Valide casos relevantes no Portal oficial do Simples Nacional. A aplicação processa os arquivos no navegador; a planilha não é enviada a um backend próprio.

Fontes:
- https://brasilapi.com.br/docs#tag/CNPJ
- https://www.gov.br/receitafederal/pt-br/assuntos/orientacao-tributaria/cadastros/consultas/dados-publicos-cnpj
- https://www8.receita.fazenda.gov.br/SIMPLESNACIONAL/Servicos/Grupo.aspx?grp=10

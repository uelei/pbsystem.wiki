# Genio das compras

## Fluxos

### Fluxo geração da pagina do produto(html + amp)

**Objetivo:** Fluxo responsavel pela a criação das paginas estáticas do produto, paginas (html e amp)
**Obrigatório:** Sim  
**Fluxo Automatizado:** Sim  
**Periodicidade:** Sempre que um novo produto for adicionando/atualizado  
**Descrição:** A pagina do produto será gerada "previamente",
com os resultados gerados pelo elasticsearch será gerado uma página estática para cada produto com todas as informações e links.

### Fluxo geração da pagina de caterogia

**Objetivo:** Fluxo responsavel pela a criação das paginas estáticas de categoria
**Obrigatório:** Sim  
**Fluxo Automatizado:** Sim  
**Periodicidade:** Sempre que um novo produto for adicionando/atualizado  
**Descrição:** 
Assim como a pagina de produto a pagina de categoria será gerada "previamente" com todos os resultados do elasticsearch, também será gerado uma pagina estática para cada categoria, ela deverá ser gerada ao se atulizar o produto (preços podem mudar).

### Fluxo tomada de decisão do Genio
**Objetivo:** Fluxo responsavel pela tomada de decisão  
**Obrigatório:** Sim  
**Fluxo Automatizado:** Sim  
**Periodicidade:** Sempre que um novo produto for adicionando/atualizado  
**Descrição:** 
Para a geração de tomada de descisao do genio deverá ser avaliado o historico de preços do produto, analizar o trend de preço e gerar o output em % de confiança que o produto pode ser comprado ou não! 


### Fluxo de busca de produto
**Objetivo:** Fluxo responsavel pela a busca do produto  
**Obrigatório:** Não o ususario pode "entrar" direto na pagina do produto  
**Fluxo Automatizado:** Não o ususario efetuará a busca  
**Periodicidade:** Manual 
**Descrição:**  Neste fluxo será determinado como o sistema efetuará as buscas no site (qual sistema usar?)


### Fluxo de busca por link
**Objetivo:** Fluxo responsavel pela a busca do produto por url
**Obrigatório:** Não o ususario pode "entrar" direto na pagina do produto  
**Fluxo Automatizado:** "Semi" o input é manual   
**Periodicidade:** Manual 
**Descrição:** 
Neste fluxo o ususário irá iserir um link e será feito uma consulta no AS para saber qual id do produto é aquele 

**ps** se um produto não existir no nosso banco de dados o mesmo deverá passar pelo nosso sistema ECommCrawler.


### Fluxo para geração relatorio produtos + aumentaram/diminuiram preço
**Objetivo:** A geração do relatorio de produtos com o maior aumento e maior diminuição de preço
**Obrigatório:** Sim
**Fluxo Automatizado:** Sim 
**Periodicidade:** Sempre que um novo produto é atualizado/inserido 
**Descrição:** 
Neste fluxo será gerado o "relatorio" de produtos que mais subiram ou abaixaram de preço 


### Fluxo para geração produtos simalares 
**Objetivo:** Fluxo responsavel pela geração de produtos simalares(mesma caterogia)
**Obrigatório:** Não o ususario pode "entrar" direto na pagina do produto  
**Fluxo Automatizado:** "Semi" o input é manual   
**Periodicidade:** Manual 
**Descrição:** Neste fluxo será gerado uma lista de produtos similares ao produto de input 

### Fluxo para geração do mapa do site
**Objetivo:** Geração do mapa do site atualizado.
**Obrigatório:** Não
**Fluxo Automatizado:** Sim
**Periodicidade:** Sempre que uma categoria/produto for adicionad0.
**Descrição:** Fluxo responsavel pela geração do arquivo sitemap seguindo os padrões google.
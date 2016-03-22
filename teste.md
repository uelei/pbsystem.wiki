# Gênio das compras

## Fluxos

### Fluxo geração da página do produto(html + amp)

**Objetivo:** Fluxo responsavel pela a criação das páginas estáticas do produto, páginas(html e amp)  
**Obrigatório:** Sim  
**Fluxo Automatizado:** Sim  
**Periodicidade:** Sempre que um novo produto for adicionando/atualizado  
**Descrição:** A página do produto será gerada "previamente"
com os resultados gerados pelo elasticsearch e será gerado uma página estática para cada produto com todas as informações e links.

### Fluxo geração da página de categoria

**Objetivo:** Fluxo responsavel pela a criação das páginas estáticas de categoria  
**Obrigatório:** Sim  
**Fluxo Automatizado:** Sim  
**Periodicidade:** Sempre que um novo produto for adicionando/atualizado  
**Descrição:** 
Assim como a página de produto a página de categoria será gerada "previamente" com todos os resultados do elasticsearch, será gerada uma página estática para cada categoria. A página deverá ser gerada ao se atulizar o produto (preços podem mudar).

### Fluxo tomada de decisão do Gênio  
**Objetivo:** Fluxo responsavel pela tomada de decisão do Gênio  
**Obrigatório:** Sim  
**Fluxo Automatizado:** Sim  
**Periodicidade:** Sempre que um novo produto for adicionando/atualizado  
**Descrição:** 
Para a geração de tomada de descisão(comprar ou não comprar) do Gênio deverá ser avaliado o historico de preços do produto, analizar o trend de preço e gerar o output em porcentagem de confiança que o produto pode ser comprado ou não! 


### Fluxo de busca de produto
**Objetivo:** Fluxo responsavel pela a busca do produto  
**Obrigatório:** Não o usuário pode "entrar" direto na página do produto  
**Fluxo Automatizado:** Não o usuário efetuará a busca  
**Periodicidade:** Manual  
**Descrição:**  Neste fluxo será determinado como o sistema efetuará as buscas no site (qual sistema usar?)


### Fluxo de busca por link
**Objetivo:** Fluxo responsavel pela a busca do produto por url  
**Obrigatório:** Não o usuário pode "entrar" direto na página do produto    
**Fluxo Automatizado:** "Semi-Automatizado" o input é manual   
**Periodicidade:** Manual  
**Descrição:** 
Neste fluxo o usuário irá inserir um link e será feito uma consulta no AS para saber qual *ID* do produto é aquele  

:warning: **obs.:** Se um produto não existir no nosso banco de dados o mesmo deverá passar pelo nosso sistema ECommCrawler.


### Fluxo para geração relatório produtos com maior aumento/redução de preço  
**Objetivo:** A geração do relatório de produtos com o maior aumento e maior diminuição de preço  
**Obrigatório:** Sim  
**Fluxo Automatizado:** Sim  
**Periodicidade:** Sempre que um novo produto é atualizado/inserido  
**Descrição:** 
Neste fluxo será gerado o "relatório" de produtos que mais subiram ou abaixaram de preço 


### Fluxo para geração produtos simalares  
**Objetivo:** Fluxo responsável pela geração de produtos simalares(mesma categoria)  
**Obrigatório:** Não o usuário pode "entrar" direto na página do produto  
**Fluxo Automatizado:** "Semi" o input é manual   
**Periodicidade:** Manual  
**Descrição:** Neste fluxo será gerado uma lista de produtos similares ao produto de input 

### Fluxo para geração do mapa do site  
**Objetivo:** Geração do mapa do site atualizado.  
**Obrigatório:** Não  
**Fluxo Automatizado:** Sim  
**Periodicidade:** Sempre que uma categoria/produto for adicionado.  
**Descrição:** Fluxo responsável pela geração do arquivo sitemap seguindo os padrões google.
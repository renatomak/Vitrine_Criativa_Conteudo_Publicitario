# Regras para cadastro de produtos

Estas regras se aplicam a qualquer inclusão ou atualização nas pastas `MAIA/`, `NANDA-SALES/` e `Gustavo/`.

1. Antes de criar uma pasta, execute `scripts/localizar-produto.ps1` com o link
   completo ou o título do anúncio.
2. Se o localizador retornar uma correspondência exata por ID ou título, não
   crie outra pasta. Atualize o cadastro existente quando os itens forem o
   mesmo produto.
3. Se houver apenas semelhança, compare as imagens, quantidade, modelo e
   características verificáveis antes de decidir.
4. Para anúncios de lojas, mantenha um `produto.json` com nome, categoria,
   aliases, plataforma, ID do produto e URL canônica sem rastreamento.
5. Para novos produtos com código conhecido, use o ID seguido de um nome descritivo em kebab-case (ex.: `1735797063137593086-guia-ogum-cristal-azul-8mm`). Sem código, use kebab-case. Preserve os nomes dos cadastros anteriores até solicitação de migração.
6. Depois de qualquer inclusão, remoção ou renomeação, execute
   `scripts/atualizar-catalogo.ps1` e confira os alertas no fim de
   `CATALOGO-PRODUTOS.md`.
7. Não consolide nem exclua cadastros duplicados existentes sem comparar todos
   os arquivos e obter autorização do usuário.

## Organização por influencer

- Use `MAIA/id-nome-do-produto/` para artigos de Umbanda, das demais religiões de matriz africana e o acervo espiritual relacionado. Não crie cadastros em `produto/maia/` ou `produtos/maia/`; a pasta `MAIA/` fica diretamente na raiz do projeto.
- Use `Gustavo/id-nome-do-produto/` para todos os novos produtos destinados a homens. Registre `personagem: "gustavo"` no `produto.json`. Esta regra vale para novos cadastros; preserve os caminhos anteriores até solicitação de migração.
- Use `NANDA-SALES/id-nome-do-produto/` para os demais produtos. Nanda é uma influencer de IA com perfil mais evangélico; respeite esse posicionamento nos novos conteúdos.
- Não crie categorias como pastas intermediárias. Preserve a categoria comercial no campo `categoria` e registre a influencer em `personagem` quando houver `produto.json`.
- Alfazemas, incensos, contas de pedra e pulseira de sete nós estão com Maia por afinidade editorial; não atribua origem africana ou uso religioso exclusivo sem evidência.
- Referências de cada personagem ficam em `referencias/maia/` e `referencias/nanda/`; referências gerais de unhas são compartilhadas.


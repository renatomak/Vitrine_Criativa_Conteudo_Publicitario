Este guia descreve a API em C:/Users/renat/OneDrive/Documentos/projetos/tiktok-criativos/criativos-ia-api. Os caminhos de configuração e Postman abaixo são relativos àquela pasta. Os produtos e resultados permanecem neste acervo.

# Integração com Vitrine Criativa

A API Java permanece responsável por autenticação, processamento Claude, PostgreSQL e cópias imutáveis das fotos no S3/MinIO. O projeto `Vitrine_Criativa_Conteudo_Publicitario` passa a ser a origem dos cadastros e fotos e o destino das análises e revisões.

## Configuração no IntelliJ

O `.env` local foi configurado com:

```dotenv
VITRINE_ROOT=C:/Users/renat/Downloads/Vitrine_Criativa_Conteudo_Publicitario
VITRINE_OWNER=postman-local
VITRINE_EXPORT_ENABLED=true
```

Recarregue o `.env` na configuração do IntelliJ e reinicie a API. A migração Flyway V3 adiciona o vínculo entre produto e pasta e a fila persistida de exportações. O usuário do JWT (`sub`) deve coincidir com `VITRINE_OWNER`; outros usuários não têm acesso ao acervo do computador. Os endpoints antigos continuam disponíveis.

Se executar a própria API em Docker, use `docker compose -f compose.yaml -f compose.vitrine.yaml up --build`. O complemento monta a pasta da Vitrine no contêiner. Isso não é necessário para a API executada no IntelliJ.

## Importação da pasta Lupo

```http
POST /api/v1/vitrine/imports
Authorization: Bearer <token>
Content-Type: application/json
```

```json
{
  "folder": "influencer-03/1736229272479761896-coeca-lupo",
  "images": ["produto-01.png", "produto-02.png", "produto-03.png"],
  "refresh": false
}
```

A resposta 200 contém o produto e seu `id`. A importação lê `produto.json` e `descricao-produto.txt`, valida as fotos e cria as referências no banco e no storage. Não altera arquivos originais, não cria outra pasta de produto e não chama Claude.

Para vincular um produto já cadastrado na API, inclua `productId` com o UUID desse produto. A primeira vinculação atualiza o cadastro com os dados da pasta e substitui sua seleção de fotos; as fotos anteriores ficam preservadas para análises históricas. O usuário precisa ser dono desse produto. Sem `productId`, é criado um cadastro na primeira importação.

Repetir a mesma importação retorna o cadastro vinculado, sem repetir uploads. Para reler arquivos modificados, use `refresh=true`. Isso atualiza o mesmo produto e troca sua seleção de imagens, preservando snapshots e fotos de análises anteriores. Alterações nos arquivos não são sincronizadas automaticamente; use a importação novamente.

Se `images` for omitido, a seleção automática considera somente `produto-NN.png`, `.jpg` e `.jpeg`. Outros nomes exigem seleção explícita. Continuam valendo os limites de seis fotos, 5 MiB por foto e 20 MiB somados. WebP não é aceito nesta versão da API. Pastas de novos produtos continuam seguindo as regras do acervo; a importação só aceita pastas existentes.

## Analisar e revisar

Depois da importação, use os endpoints habituais:

1. `POST /api/v1/products/{id}/analyses`, com `Idempotency-Key`.
2. `GET /api/v1/analyses/{analysisId}`, até finalizar.
3. `PATCH /api/v1/analyses/{analysisId}/review`, para correção/aprovação humana.

Cada conclusão, falha ou revisão gera uma exportação persistida, processada a cada cinco segundos:

```text
influencer-03/1736229272479761896-coeca-lupo/
  produto.json
  descricao-produto.txt
  produto-01.png
  analises/
    <analysisId>/
      execucao/
        entrada.json
        resultado.json
        dossie.md
        consumo.json
        revisoes.json
      revisoes/
        <reviewId>/
          entrada.json
          resultado.json
          dossie.md
          consumo.json
          revisoes.json
```

`entrada.json` contém o snapshot de dados, IDs e hashes das imagens usadas; as cópias dos bytes usados continuam no storage. `resultado.json` registra status, resultado validado, resultado original da IA e erro, quando houver. Uma falha sem resultado validado também gera registro, sem inventar um dossiê. `consumo.json` registra a auditoria disponível. Os arquivos de uma execução ou revisão não são substituídos por revisões futuras.

## Conferir a exportação

- `GET /api/v1/vitrine/analyses/{analysisId}/exports`: retorna as exportações com estado `PENDENTE`, `EXPORTADO` ou `ERRO` e a pasta relativa.
- `POST /api/v1/vitrine/analyses/{analysisId}/exports/retry`: recoloca exportações com erro na fila após corrigir o acesso à pasta.

A exportação não faz chamadas de IA. Em queda da API, os jobs pendentes continuam no banco e serão retomados. Cada arquivo é preparado temporariamente antes de ser publicado. Arquivos já existentes só são aceitos se tiverem conteúdo idêntico; uma edição manual divergente exige resolver o conflito antes de repetir. Considere a exportação completa apenas com status `EXPORTADO`.

As análises anteriores à vinculação da pasta permanecem no PostgreSQL. A exportação automática é criada nas próximas conclusões e revisões; não há migração automática de análises antigas.

## Postman

Importe `postman/Vitrine-Lupo.postman_collection.json` e use o ambiente **Lupo — Local** com token atualizado. A primeira chamada importa a pasta; ela substitui o cadastro manual e os três uploads separados. As chamadas seguintes continuam o fluxo de análise e revisão e permitem conferir a exportação.

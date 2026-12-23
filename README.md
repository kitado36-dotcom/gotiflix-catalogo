# Gotiflix: catálogo

Este repositório guarda o catálogo que o app Gotiflix baixa. O arquivo é o `catalogo.json`.

## Como o app usa

- Lê o catálogo ao abrir e a cada 5 minutos.
- O dono publica pelo Painel do dono, dentro do app. Uma publicação nova pode levar alguns minutos para aparecer.

## Configurar (dono)

1. Envie estes arquivos para um repositório **público**.
2. No app, preencha `resources\app\config.json` antes de instalar e de distribuir, mantendo o `clientId`:

   ```json
   { "clientId": "1585063677785284660", "repo": "kitado36-dotcom/gotiflix-catalogo" }
   ```

3. No GitHub, abra Settings → Developer settings → Fine-grained tokens. Crie um token só para este repositório, com **Contents: Read and write**.
4. No app, entre com a conta do dono no Discord, abra o Painel do dono e cole o token.
5. Salve um título. O app deve responder "Publicado para todos".

## Cuidados

- Nunca grave token ou client secret em arquivos deste repositório.
- O repositório é público: qualquer pessoa consegue ler os títulos e os links do catálogo.
- Evite editar o `catalogo.json` à mão. Um erro de vírgula impede os apps de atualizar.
- Quando o token vencer, gere outro e cole no painel.

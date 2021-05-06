# Manipulando o arquivo .isadb

## Adicionando comentários

Para adicionar comentários pelo próprio `.isadb`. Coloque uma `#` antes dele. Exemplo:
```
#Eu sou um comentário!
```
Esses comentários não serão lidos como valores no `get`


Exemplo:
```js
db.get('Eu sou um comentário!') //undefined
```

## Adicionando valores

Para adicionar valores, coloque um `$` antes, e para definir de fato, coloque um `[]` depois do nome da chave.

Exemplo:
```
$NomeDaChave[ValorDaChave]
```

Como já informado. Você pode gerar ele pelo js:

```js
console.log('NomeDaChave') //ValorDaChave
```
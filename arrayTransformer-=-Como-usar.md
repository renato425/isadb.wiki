# ArrayTransformer

O **array transformer** foi criado para facilitar um pouquinho mais a manipulação de arrays pelo isadb. Com ele você pode transformar **strings em arrays** e **arrays em strings**.

Criado para ajudar no isadb normal

### Iniciando...

para iniciar, coloque isso aqui no js (o arquivo que você vai manipular)

```js
const isadb = require('isadb.js')
const arrayTransformer = new isadb.arrayTransformer()
```


### .stringToArray

Transforma uma string em um array.

Você pode fazer isso no array do `set`. Para transformar um array que seria usado no set. Para retornar no console por exemplo

```js
arrayTransformer.stringToArray('[Arroz, Feijão, e Batata]') //['Arroz', 'Feijão', 'e Batata']
```

Exemplo no `console`:
```js
console.log(arrayTransformer.stringToArray('[Arroz, Feijão, e Batata']')) // ['Arroz', 'Feijão', 'e Batata']
```


### .arrayToString

Transforma um array em uma string

Você pode usar isso no `set` por exemplo. Para setar um novo array, deixando o set de arrays um pouquinho mais fácil

```js
arrayTransformer.arrayToString(['Arroz', 'Feijão', 'e Batata']) //[Arroz, Feijão, e Batata]
```

Exemplo no `set`:
```js
let setArray = arrayTransformer.arrayToString(['Pimenta', 'Coentro', 'Salsinha'])
db.set('newArray', `setArray(${setArray})`)
```
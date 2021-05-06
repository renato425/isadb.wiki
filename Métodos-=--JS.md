# Como usar os métodos pelo JS!

Os métodos são bem fáceis de utilizar! Com apenas alguns minutinhos de estudos você já entende boa parte dos métodos pelo Javascript!

### Setando no .isadb
```js
db.set('newSet', 'valorzinho bacana!')
```
Seta um arquivo na db. Você pode configurar ele acessando a db. Ou pode você editar pelo JS, removendo ele e adicionando novamente!

*Como vai ficar seu db.isadb*

```

$newSet[valorzinho bacana!]
```



### Adicionando comentários no .isadb
```js
db.addComent('Olá! Eu sou um comentário!')
```
Como queremos um arquivo de fácil visualização. Adicionamos o `addComent` para melhorar isso.

*Como vai ficar seu db.isadb*

```

$newSet[valorzinho bacana!]
#Olá! Eu sou um comentário!
```


### Gerando esses valores

```js
db.get('newSet')
```
Ele retorna um arquivo para você! Você pode ver em ação no console, ou colocando em funções. Vou dar um exemplo pelo [discord.js](https://www.npmjs.com/package/discord.js)

```js
bot.on('message', message => {

if (message.content.startsWith('!message')) {
message.channel.send(db.get(`message_${message.author.id}`))
}
})
```

*Exemplo do `db.isadb` nesse caso*

```

$newSet[valorzinho bacana!]
#Olá! Eu sou um comentário!
$message_394076891801190410[Olá Renato!]
```

### Removendo esses arquivos

```js
db.remove('newSet')
```

Remove um valor da db. Deletando ele do isadb e não sendo mais possível retornar ele pelo `get`

*Exemplo do `db.isadb` no outro exemplo acima*
```

#Olá! Eu sou um comentário!
$message_394076891801190410[Olá Renato!]
```


## Setando outras coisas além de strings!

A partir da versão `0.0.4-alpha` você agora pode adicionar arrays e números apenas adicionando mais coisas no seu `set`

**Adicionando números**

```js
db.set('newNumber', 'setNumber(500)')
//você também pode adicionar números "float"
db.set('newNumber2', 'setNumber(500.150)')
```

Ele retornará um número! Cuidado para não setar outra coisa!
```js
console.log(db.get('newNumber')) //500
console.log(typeof db.get('newNumber')) //number
console.log(db.get('newNumber2')) //500.15
console.log(typeof db.get('newNumber2')) //number
```


**Adicionando arrays**

```js
db.set('newArray', 'setArray([Olá!, Tudo bem?!, Eu sou um array! :)])')
```

Você vai poder retornar eles pelo JS
```js
console.log(db.get('newArray')) //['Olá!', 'Tudo bem?!', 'Eu sou um array! :)']
console.log(db.get('newArray')[2]) //Eu sou um array! :)
```
Como banco de dados foi escolhido o banco não relacional *Firebase*, clique [aqui](https://firebase.google.com/?hl=pt-br) para saber mais.

### Estrutura do banco 🎲

O banco apresenta a seguinte estrutura baseada em *JSON*:

> *Exemplo:*
```
{
    "produtos": [
        {
            "id": 1,
            "imagem": "",
            "nome": "Blusa Social Branca",
            "preco": 13.99,
            "preco_promocional": 10.00,
            "em_promocao": true,
            "prestacoes": "2x $4.99",
            "tamanhos_disponiveis": [
                {
                    "valido": false,
                    "tamanho": "PP",
                    "sku": "1_0_PP"
                },
                {
                    "valido": true,
                    "tamanho": "P",
                    "sku": "1_0_P"
                },
                {
                    "valido": true,
                    "tamanho": "M",
                    "sku": "1_0_M"
                },
                {
                    "valido": true,
                    "tamanho": "G",
                    "sku": "1_0_G"
                },
                {
                    "valido": true,
                    "tamanho": "GG",
                    "sku": "1_0_GG"
                }
            ],
            "selo": true,
            "discount": 30,
            "categorias": [
                "moda"
            ]
        }
    ]
}
```

### Referências:
* [JSON](https://www.devmedia.com.br/o-que-e-json/23166)
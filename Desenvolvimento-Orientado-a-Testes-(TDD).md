#### Contratos de API
São as regras de entrada e saída de dados da API, essas regras são padrões definidos e comportamentos esperados.
Vamos passar por 3 contratos e fazer ciclos TDD em cima deles.

#### Definindo cenários de teste
1. Começamos interpretando os requisitos e pensando nos comportamentos que vamos implementar e na estrutura do código.<br/>
![primeiro contrato](https://github.com/nnnnadia/trybe-exercicios/blob/main/modulo3-back-end/bloco22-introducao-desenvolvimento-web-nodejs/dia22-3/cacao-trybe/img/contrato1.png)

#### Escrevendo testes
Antes de tudo um resumo de como instalar as ferramentas.
<details>
	<summary> Instalando as ferramentas </summary>

- Comandos iniciais 
~~~bash
npm init -y
npm install -D mocha@10.0.0 chai@4.3.6 chai-http@4.3.0
~~~
- A árvore dos arquivos
~~~text
.
├── src
├── tests/
│   └── integration/
│       └── chocolates.test.js
└── package.json
~~~
- package.json
~~~json
"scripts": {
	"test": "mocha ./tests/integration --exit"
},
~~~
</details>

2. Em cima destas ideias começamos a escrever os testes descrevendo quais cenários da nossa aplicação iremos verificar.
3. Depois, escrevemos as respostas esperadas para cada cenário, também chamadas de **asserções**.

- chocolates.test.js
~~~javascript
const chai = require('chai');
const chaiHttp = require('chai-http');
const app = require('../../src/app');

const { expect } = chai;

chai.use(chaiHttp);

describe('Testando a API Cacao Trybe', function () {
  describe('Usando o método GET em /chocolates', function () {
    it('Retorna a lista completa de chocolates!', async function () {
      const output = [
        { id: 1, name: 'Mint Intense', brandId: 1 },
        { id: 2, name: 'White Coconut', brandId: 1 },
        { id: 3, name: 'Mon Chéri', brandId: 2 },
        { id: 4, name: 'Mounds', brandId: 3 },
      ];

      const response = await chai
        .request(app)
        .get('/chocolates');
      expect(response.status).to.be.equal(200);
      expect(response.body.chocolates).to.deep.equal(output);
    });
  });
});
~~~

#### Implementação do código
4. Com os testes prontos começamos a codar pensando nos testes até completar a cobertura deles.

<details>
<summary> Instalando as ferramentas </summary>

- Comandos
~~~bash
npm install express@4.17.1
~~~
- A árvore dos arquivos
~~~text
.
├── src/
│   ├── files/
│   │   └── cacaoTrybeFile.json
│   ├── app.js
│   └── cacaoTrybe.js
├── tests/
│   └── integration/
│       └── chocolates.test.js
└── package.json
~~~

</details>

- app.js
~~~javascript
const express = require('express');
const cacaoTrybe = require('./cacaoTrybe');
const app = express();

app.get('/chocolates', async (req, res) => {
  const chocolates = await cacaoTrybe.getAllChocolates();
  res.status(200).json({ chocolates });
});

module.exports = app;
~~~

- cacaoTrybeFile.json
~~~json
{
    "brands": [
        {
            "id": 1,
            "name": "Lindt & Sprungli"
        },
        {
            "id": 2,
            "name": "Ferrero"
        },
        {
            "id": 3,
            "name": "Ghirardelli"
        }
    ],
    "chocolates": [
        {
            "id": 1,
            "name": "Mint Intense",
            "brandId": 1
        },
        {
            "id": 2,
            "name": "White Coconut",
            "brandId": 1
        },
        {
            "id": 3,
            "name": "Mon Chéri",
            "brandId": 2
        },
        {
            "id": 4,
            "name": "Mounds",
            "brandId": 3
        }
    ]
}
~~~

- cacaoTrybe.js
~~~javascript
const fs = require('fs').promises;
const { join } = require('path');

const readCacaoTrybeFile = async () => {
  const path = '/files/cacaoTrybeFile.json';
  try {
    const contentFile = await fs.readFile(join(__dirname, path), 'utf-8');
    return JSON.parse(contentFile);
  } catch (error) {
    return null;
  }
};

const getAllChocolates = async () => {
  const cacaoTrybe = await readCacaoTrybeFile();
  return cacaoTrybe.chocolates;
};

module.exports = {
    getAllChocolates,
};
~~~

##

#### [Dublês de Teste :arrow_right:](./Dublês-de-Teste)


#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#bloco-22-introdu%C3%A7%C3%A3o-ao-desenvolvimento-web-com-nodejs)
#### Refatorando o código do 1º contrato
Vamos utilizar um dublê para a função de leitura `fs` porque o gerenciamento de arquivos ultrapassa o escopo dos nossos testes.

Utilizaremos um tipo de _test double_ chamado `stub`, são objetos que podemos utilizar para simular interações com dependências externas.

<details>
	<summary> Instalando as ferramentas </summary>

- Comando
~~~bash
npm install -D sinon@14.0.0
~~~
</details>

- chocolates.test.js
~~~javascript
// const chai = require('chai');
const sinon = require('sinon');
const fs = require('fs');
// const chaiHttp = require('chai-http');
// const app = require('../../src/app');

// const { expect } = chai;
// chai.use(chaiHttp);

const mockFile = JSON.stringify({
  brands: [
    {
      id: 1,
      name: 'Lindt & Sprungli',
    },
    {
      id: 2,
      name: 'Ferrero',
    },
    {
      id: 3,
      name: 'Ghirardelli',
    },
  ],
  chocolates: [
    {
      id: 1,
      name: 'Mint Intense',
      brandId: 1,
    },
    {
      id: 2,
      name: 'White Coconut',
      brandId: 1,
    },
    {
      id: 3,
      name: 'Mon Chéri',
      brandId: 2,
    },
    {
      id: 4,
      name: 'Mounds',
      brandId: 3,
    },
  ]});

// describe('Testando a API Cacao Trybe', function () {
  beforeEach(function () {
    sinon.stub(fs.promises, 'readFile')
      .resolves(mockFile);
  });

  afterEach(function () {
    sinon.restore();
  });
// 	describe('Usando o método GET em /chocolates', function () {
//     it('Retorna a lista completa de chocolates!', async function () {
//       const output = [
//         { id: 1, name: 'Mint Intense', brandId: 1 },
//         { id: 2, name: 'White Coconut', brandId: 1 },
//         { id: 3, name: 'Mon Chéri', brandId: 2 },
//         { id: 4, name: 'Mounds', brandId: 3 },
//       ];

//       const response = await chai
//         .request(app)
//         .get('/chocolates');
//       expect(response.status).to.be.equal(200);
//       expect(response.body.chocolates).to.deep.equal(output);
//     });
//   });
// });
~~~

##

#### [:arrow_left: Desenvolvimento Orientado a Testes (TDD)](./Desenvolvimento-Orientado-a-Testes-(TDD)) | [Finalizando a API :arrow_right:](./Finalizando-a-API)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#bloco-22-introdu%C3%A7%C3%A3o-ao-desenvolvimento-web-com-nodejs)
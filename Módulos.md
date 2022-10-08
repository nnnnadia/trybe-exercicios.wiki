#### Sistema de módulos

Um módulo é uma ou mais funcionalidades isoladas em um arquivo.

##### Módulos internos
Ou _core_ estão inclusos no Node.js quando o instalamos. Por exemplo:
- [`fs`](https://nodejs.org/api/fs.html): interação com sistema de arquivos.
- [`url`](https://nodejs.org/api/url.html): lê e manipula URLs.
- [`util`](https://nodejs.org/api/util.html): ferramentas e funcionalidades úteis para programadores.
- [`os`](https://nodejs.org/api/os.html): ferramentas e funcionalidades relacionadas ao sistema operacional.

##### Módulos locais
São aqueles definidos na nossa aplicação.

##### Módulos de terceiros
São os pacotes que foram criados por outras pessoas e disponibilizados cia `npm`.

#### Exportando módulos

~~~javascript
// funksAndValues.js

const knownValue = 42;
const functionality = (num) => num * knownValue;

module.exports = {
	knownValue,
	functionality,
};
~~~

~~~javascript
// app.js

const importedValues = require('./funksAndValues');

const result = importedValues.functionality(2);
~~~

ou

~~~javascript
//app.js

const { functionality } = require('.funksAndValues');

const result = functionality(2);
~~~

#### Importando módulos

##### Módulos locais

Já vimos anteriormente como fazer a exportação e importação individual de cada arquivo, agora vamos ver uma boa prática ao exportar módulos locais.

~~~javascript
// usefulModule/functionality-1.js
const func1 = () => console.log('A very useful functionality');

module.exports = func1;

// usefulModule/functionality-2.js
const func2 = () => console.log('Aanother useful functionality');

module.exports = func2;
~~~

~~~javascript
// usefulModule/index.js

// é possível escolher qualquer nome
const funcionality1 = require('./functionality-1');
const funcionality2 = require('./functionality-2');

module.exports = { functionality1, functionality2 };
~~~

~~~javascript
// outraAplicacao/index.js
const usefulModule = require('./usefulModule');

usefulModule.functionality1();
~~~

##### Módulos internos

Devemos apenas passar o nome do pacote como parâmetro para a função `require`.

~~~javascript
const fs = require('fs');

fs.readFileSync('.someFile.txt');
~~~

##### Módulos de terceiros

Da mesma forma que os módulos internos, porém é necessário realizar a instalação previamente. Os arquivos serão baixados no `node_modules` (auto explicativo, huh?).

~~~bash
npm install moduleName
~~~

~~~javascript
const moduleName = require('moduleName');

moduleName.doSomething();
~~~

##

#### [:arrow_left: O que é o Node.js e porquê usá lo](./O-que-é-o-Node.js-e-porquê-usá-lo) | [NPM :arrow_right:](./NPM)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#se%C3%A7%C3%A3o-4-introdu%C3%A7%C3%A3o-ao-desenvolvimento-web-com-nodejs)
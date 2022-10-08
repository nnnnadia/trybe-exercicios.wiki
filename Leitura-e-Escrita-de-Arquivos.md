### fs.promises

Existem outros módulos de leitura e escrita no `fs`, mas os mais performáticos e legíveis são o `fs.promises.readFile` e o `fs.promises.writeFile`
~~~javascript
const fs = require('fs').promises;
const path = require('path');

const readJsonFile = async () => {
  try {
    const data = await fs.readFile(path.resolve(__dirname, 'path/to/file.json'), 'utf-8');
    const result = await JSON.parse(data);
    return result;
  } catch(err) {
    // treat error
  }
};

const writeJsonFile = async (data) => {
  try {
    const result = await JSON.stringfy(data);
    await fs.writeFile(path.resolve(__dirname, 'path/to/file.json'), result);
  } catch(err) {
    // treat error
  }
};
~~~

##

#### [:arrow_left: Fluxo Assíncrono](./Fluxo-Assíncrono)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#se%C3%A7%C3%A3o-4-introdu%C3%A7%C3%A3o-ao-desenvolvimento-web-com-nodejs)

#### Como instalar
Para instalar globalmente:
~~~bash
npm install -g typescript
~~~
Agora podemos executar o `tsc`  da seguinte forma:
~~~bash
tsc nomeDoArquivo.ts
~~~
Sem a instalação global executamos assim:
~~~bash
npx tsc nomeDoArquivo.ts
~~~

#### Executando

Agora com os arquivos `.ts` traduzidos para `.js` basta rodar o arquivo com o `node`:
~~~bash
node nomeDoArquivo.js
~~~

**Obs:** A melhor prática para o uso do TypeScript é instalá-lo como uma devDependency através do `npm i -D typescript`, isso garante que todas as pessoas que forem compilar o projeto estarão usando a mesma versão.

##

#### [:arrow_left: Tipagem (dicas de tipo)](./Tipagem-(dicas-de-tipo)) | [Introdução ao TSConfig :arrow_right:](./Introdução-ao-TSConfig)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#se%C3%A7%C3%A3o-8-introdu%C3%A7%C3%A3o-ao-typescript)

O que define um projeto TypeScript é a presença de um arquivo `tsconfig.json`, nele está presente variáveis de configuração que definirão como o código será compilado.

#### Criando o arquivo

É possível criar um arquivo com configurações padrão automaticamente através do comando: 
~~~bash
tsc --init
# ou
npx tsc --init
~~~

~~~json
{
  "compilerOptions": {
    /* Visit https://aka.ms/tsconfig.json to read more about this file */

    /* Projects */
    [...]
    /* Language and Environment */
    "target": "es2016",                                  /* Set the JavaScript language version for emitted JavaScript and include 
    [...]

    /* Modules */
    "module": "commonjs",                                /* Specify what module code is generated. */
    "rootDir": "./",                                     /* Specify the root folder within your source files. */
    [...]

    /* JavaScript Support */
    [...]

    /* Emit */
    "outDir": "./",                                      /* Specify an output folder for all emitted files. */
    [...]

    /* Interop Constraints */
    "esModuleInterop": true,                             /* Emit additional JavaScript to ease support for importing CommonJS modules.
    [...]

    /* Type Checking */
    "strict": true,                                      /* Enable all strict type-checking options. */
    [...]
  }
}
~~~

##

#### [:arrow_left: TSC - TypeScript Compiler](./TSC---TypeScript-Compiler) | [Tipos e Subtipos :arrow_right:](./Tipos-e-Subtipos)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#se%C3%A7%C3%A3o-8-introdu%C3%A7%C3%A3o-ao-typescript)

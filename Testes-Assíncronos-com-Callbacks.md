### Sintaxe

Para realizar os testes em funções assíncronas devemos esperar pelo retorno (pela função estar pronta, *done*) dela.
> ~~~javascript
> test('the data is peanut butter', done => {
>   function callback(data) {
>     try {
>       expect(data).toBe('peanut butter');
>       done();
>     } catch (error) {
>       done(error);
>     }
>   }
>   fetchData(callback);
> }):
> ~~~
> Retirado da documentaço do Jest.

##

#### [⬅️ Lidando com erros em operações assíncronas](./Lidando-com-erros-em-operações-assíncronas) | [Setup e Teardown ➡️](./Setup-e-Teardown)

#### [:rocket: Voltar](./home#bloco-9-javascript-e-testes-assíncronos)

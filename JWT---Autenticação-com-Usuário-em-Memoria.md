### JWT (JSON Web Token) <br />
WT (JSON Web Token) é um sistema de transferência de dados que pode ser enviado via POST ou em um cabeçalho HTTP (header) de maneira “segura”, essa informação é assinada digitalmente por um algoritmo HMAC, ou um par de chaves pública/privada usando RSA. Podemos ver na imagem a baixo um cenário onde será requisitado um token através do Verbo HTTP POST, que irá devolver um token validado para que nas próximas requisições que utilizem os Verbos HTTP possam utilizar
[Saber mais](https://imasters.com.br/desenvolvimento/json-web-token-conhecendo-o-jwt-na-teoria-e-na-pratica).<br />

A implementação de autenticação de Usuário em memoria estão dentro do pacote **config** dento do pacote: com.br.api.api.config<br />
Execulte o comando git checkout na [branch](01-JWT-AUTHENTICATION-EXAMPLE-USER-IN-MEMORY) **_01-JWT-AUTHENTICATION-EXAMPLE-USER-IN-MEMORY_**
<br />

1. Exemplo de configuração de Usuário e senha

![](https://github.com/renatoredes/api/blob/DOCUMENTATION/wiki/img/exemplos/jwtPostmanUsuarioEsenha.png)

2. Exemplo: através do post obtemos o Token WT

![Token WT](https://github.com/renatoredes/api/blob/DOCUMENTATION/wiki/img/exemplos/jwtPostmanObterToken.png)

3. Exemplo: Passando o tokén no Get para obter uma lista de pessoas

![listar pessoa](https://github.com/renatoredes/api/blob/DOCUMENTATION/wiki/img/exemplos/jwtPostmanPassarToken.png)
<br />




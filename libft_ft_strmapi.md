## ft_strmapi

<br>

Função | ft_strmapi
:------------ | :-------------
Descrição | Aplica a função f para cada caractere da string s para criar uma nova string com malloc resultado de sucessivas aplicações de f.
Protótipo | char *ft_strmapi(char const *s, char (*f)(unsigned int, char));
Parâmetros | s: A string que será iterada<br> f: a função que será aplicada em cada caracter
Retorno | Retorna a string criada pelo resultado de sucessivas aplicações de f ou retorna NULL se alocação falhar.


## ft_substr
em desenvolvimento

<br>

Função | ft_substr
:------------ | :-------------
Descrição | Aloca (com malloc(3)) e retorna uma substring a partir da string s. A substring começa no índice 'start' e tem o tamanho 'len'
Protótipo | char *ft_substr(char const *s, unsigned int start, size_t len);
Parâmetros | s: a string de onde será obtida a substring<br>start: O índice relacionado ao início da substring dentro da string<br>len: o tamanho máximo da string
Retorno | Retorna a substring ou NULL se a alocação de memória falhar

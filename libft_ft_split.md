## ft_split

<br>

Função | ft_split
:------------ | :-------------
Descrição | Aloca (com malloc (3)) e retorna uma matriz de strings obtidas pela divisão da string s, usando o caractere c como um delimitador. A matriz deve ser finalizada por um ponteiro NULL.
Protótipo | char **ft_split(char const *s, char c);
Parâmetros | s: a string a ser dividida<br>c: o caractere delimitador.
Retorno | Retorna a matriz de strings resultado da divisão. Se a alocação de memória falhar, retorna NULL. 

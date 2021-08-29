## ft_atoi
Trata-se de uma função para converter string em números inteiros. A função ft_atoi do projeto Libft é uma reprodução da função original atoi que faz parte da biblioteca stdlib.h.

<br>

Função | ft_atoi
:------------ | :-------------
Protótipo | int   ft_atoi(char *str)
Parâmetros | **str** é string (tipo char) que contém o número
Retorno | Retorna o número do tipo inteiro
Descrição | A função ft_atoi converte uma string em um número inteiro (tipo int).

<br>

### Testes & Gestão de erros 
<br>

&nbsp; | Entrada | Saída Esperada
:----------- | :------------ | :-------------
1 | 0 | 0
2 | 546:5 | 546
3 | -4886 | -4886
4 | +548 | 548
5 | 054854 | 54854
6 | 000074 | 74
7 | +-54 | 0
8 | -+48 | 0
9 | --47 | 0
10 | ++47 | 0
11 | +47+5 | 47
12 | -47-5 | -47
13 | \e475 | 0
14 | \t\n\r\v\f  469 \n | 469
15 | -2147483648 | -2147483648
16 | 2147483647 | 2147483647
17 | \t\n\r\v\fd469 \n | 0
18 | \n\n\n  -46\b9 \n5d6 | -46
19 | &nbsp; | 0

(Testes obtidos a partir da [war-machine](https://github.com/ska42/libft-war-machine/tree/master/tests))
<br>
<br>
<br>
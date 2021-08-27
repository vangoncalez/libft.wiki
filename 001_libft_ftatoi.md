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
### Código comentado
<br>
Como o objetivo final desse projeto é fazer uma biblioteca, todos os arquivos terão o include da libft.h. Informações sobre a criação da biblioteca está detalhada no wiki do arquivo libft.h. <br>

Código completo dessa função em [ft_atoi.c](https://github.com/vangoncalez/42sp_formacao/blob/main/Projeto001_libft/ft_atoi.c)<br><br>


	#include "libft.h"

Esse passo poderia ser feito diretamente dentro da função ft_atoi. Entretanto, já pensando em aumentar algumas funcionalidades da libft.h, separei como uma nova função. A função ft_isspace é uma reprodução da função isspace que é parte da biblioteca ctype.h. 

A função recebe como parâmetro um caractere do tipo char, em seguida o converte (faz o cast) para o tipo unsigned char e verifica se é algum tipo de espaço: '\t' é uma tabulação, '\n' é uma quebra de linha, '\v' é uma tabulação vertical, '\f' um form feed, '\r' o enter e ' ' o espaço propriamente dito. Retorna 1 sé é verdadeiro para uma das condições acima, ou 0 se é falso.


	int	ft_isspace(char c)
	{
		c = (unsigned char)c; 
		if (c == '\t' || c == '\n' || c == '\v' || c == '\f' || c == '\r'
			|| c == ' ')
			return (1);
		return (0);
	}

A função ft_atoi recebe um parâmetro de um ponteiro do tipo char (no caso char *str) e retorna um número inteiro. 

	int	ft_atoi(char *str)
	{
		int	neg;
		int	i;
		int	num;

		i = 0;
		neg = 1;
		num = 0;

A primeira verificação é que não exista espaço no início do char. Para isso, criei uma variável de iteração i, declarada como int, fazendo a verificação e incrementando até que não tenha mais nenhum espaço.

		while (ft_isspace(str[i]))
			i++;

A segunda verificação é para encontrar sinais negativos e positivos no início da variável. Este trecho trecho verifica apenas o primeiro caractere após a verificação de espaço. Isso faz parte da funcionalidade da função original. Se encontrar um sinal negativo, armazena na variável neg.

		if (str[i] == '-' || str[i] == '+')
		{
			if (str[i] == '-')
				neg *= -1;
			i++;
		}

A última parte da função, percorre os demais caracteres, verificando se são números e faz operação para armazenar na variável num. Lembrando que se em algum momento houver um caractere não numérico, o while é interrompido, independente de haver novos números após isso.

		while (str[i] >= 48 && str[i] <= 57)
		{
			num = num * 10 + (str[i] - 48);
			i++;
		}
		return (num * neg);
	}
Por fim, a função retorna o número multiplicado pela variável neg, que pode ser positiva ou negativa dependendo do trecho anterior da função. 
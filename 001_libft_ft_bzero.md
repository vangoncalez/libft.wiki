## ft_bzero
Trata-se de uma função para apagar os dados, substituindo por '\0'. A função ft_bzero do projeto Libft é uma reprodução da função original bzero que faz parte da biblioteca strings.h.

<br>

Função | ft_bzero
:------------ | :-------------
Protótipo | void    bzero(void *s, size_t n);
Parâmetros | s é um pointeiro (tipo void) que contém o endereço de memória que marca o início de onde se quer apagar os dados<br>n é a quantidade de bytes que serão apagados.
Retorno | -
Descrição | A função ft_bzero preenche a quantidade de bytes passadas por parâmetro a partir de um ponteiro também indicado por parâmetro.

<br>

### Testes & Gestão de erros 
<br>

Para testar a função ft_bzero, podemos, por exemplo, criar uma string str e printar com o write da biblioteca unistd.h. 

	char	str[16] = "Teste de String";

	write(1,&str,15);
	write(1,"\n",2);
	ft_bzero(str, 3);
	write(1,&str,15);
	write(1,"\n",2);

* Esta não é a melhor maneira de declarar e criar uma string, mas para a finalidade desse teste simples, vamos manter assim.
 
E ao executar nossos testes devemos obter a saída abaixo, onde a segunda string teve os 3 primeiros bytes da memória transformados em '\0'.

	Teste de String
	te de String

<br>
<br>
<br>

### Código comentado

<br>
Como o objetivo final desse projeto é fazer uma biblioteca, todos os arquivos terão o include da libft.h. Informações sobre a criação da biblioteca está detalhada no wiki do arquivo libft.h. <br>

A função ft_bzero irá receber um ponteiro *str e a quantidade de bytes n. Em seguida, chamará a função memset, que tem a função de adicionar qualquer caractere (não somente o caractere nulo) em um endereço de memória. Para isso, passamos o segundo parâmetro = 0.  

	#include "libft.h"

	void	ft_bzero(void *str, size_t n )
	{
		ft_memset(str, 0, n);
	}

Mais detalhes -> ver função ft_memset.
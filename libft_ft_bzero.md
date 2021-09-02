## ft_bzero

<br>

Função | ft_bzero
:------------ | :-------------
Descrição | A função ft_bzero preenche a quantidade de bytes passadas por parâmetro a partir de um ponteiro também indicado por parâmetro.
Protótipo | void	ft_bzero(void *str, size_t n )
Parâmetros | s é um pointeiro (tipo void) que contém o endereço de memória que marca o início de onde se quer apagar os dados<br>n é a quantidade de bytes que serão apagados.
Retorno | -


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
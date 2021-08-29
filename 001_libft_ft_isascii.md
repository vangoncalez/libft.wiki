## ft_isascii

<br>

Função | ft_isascii
:------------ | :-------------
Descrição | A função isascii () testa se um determinado caractere, pode ser representado como um caractere ASCII.
Protótipo | int	ft_isascii(int c);
Parâmetros | c: é o caracter a ser verificado.
Retorno | Retorna um valor diferente de zero se for um caractere ASCII e zero se não for.


<br>

### Testes & Gestão de erros 
<br>

```
int main(void)
{
   int c;

   for (c = 123; c <= 132; c++) {
      if (isascii(c))
         printf("C: %d - O caracter é %c\n", c, c);
      else
         printf("C: %d - O caracter não pode ser representado pela ASCII\n", c);
   }
   return 0;
}
```
&nbsp; | Entrada | Saída Esperada
:----------- | :------------ | :-------------
1 | 123| O caracter é {
2 | 124| O caracter é |
3 | 125| O caracter é }
4 | 126| O caracter é ~
5 | 127| O caracter é 
6 | 128| O caracter não pode ser representado pela ASCII
7 | 129| O caracter não pode ser representado pela ASCII
8 | 130| O caracter não pode ser representado pela ASCII
9 | 131| O caracter não pode ser representado pela ASCII
10 | 132| O caracter não pode ser representado pela ASCII




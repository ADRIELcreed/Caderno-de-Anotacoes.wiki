### Lista de tuplas
- Uma **"lista de tuplas"** é uma lista que faz referência a uma ou mais tuplas, essa lista é mutável, ou seja, a referenciação dela pode ser modificada, mas os objetos das tuplas não podem ser modificados.

> lek1 = ("Pedro", 14)
>
> lek2 = ("Lucas", 20)
>
> lekzinhos = [lek1, lek2]
>
> "lekzinhos[0][0]" retorna
>'Pedro'
>
> lekzinhos[0][0] = "Lara" #Erro 
>
>TypeError: 'tuple' object does not support item assignmentt
***

### Tupla de listas
- Uma **"Tupla de listas"** é uma tupla que faz referência a uma ou mais listas. A referência que essa tupla faz não pode ser modificada, mas os objetos dessas listas podem ser modificados.

> pessoa1 = ["Felipe", 12]
>
> pessoa2 = ["Manuela", 4]
>
> tupla = (pessoa1, pessoa2)
>
>
> pessoa3 = ["Gustavo", 1]
>
> print(tupla) imprime (['Felipe', 12], ['Manuela', 4])
>
> #tupla.append(pessoa3) 
>
> AttributeError: 'tuple' object has no attribute 'append'
>
>
>>pessoa1.append("2008")
>>
>> print(pessoa1) imprime ['Felipe', 12, '2008']



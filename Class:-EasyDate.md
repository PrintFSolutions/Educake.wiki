## [educake.controller.EasyDate][EasyDate] ##
A classe EasyDate serve para facilitar a utilização de datas (da classe `java.util.Date`) e também seguir nossa sequência padrão de datas.

### Modo de Uso ###
É necessária apenas uma instância da classe com a data desejada e passar o método `.toDate()` para que seja gerado o objeto do tipo Date() com os valores corretos em milissegundos, sem a necessidade de utilização de outras classes como a `Gregorian Calendar` (é usada internamente), deixando a linha mais limpa.  
`Date data = new EasyDate(dia, mes, ano).toDate();`  

**Obs:** É possível que a mesma seja transformada em classe/métodos estáticos, podendo ser utilizado diretamente com:  
`Date data = EasyDate.toDate(dia, mes, ano);`  
Sem a necessidade de uma instância.

[EasyDate]: https://github.com/PrintFSolutions/Educake/blob/master/src/main/java/io/github/printf/educake/controller/EasyDate.java
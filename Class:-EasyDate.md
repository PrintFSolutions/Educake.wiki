## [educake.controller.EasyDate][EasyDate] ##
A classe EasyDate serve para facilitar a utilização de datas (da classe `java.util.Date`) e também seguir nossa sequência padrão de datas.

### Modo de Uso ###
É necessário apenas chamar a classe (não é necessário instanciar) e utilizar o método `.toDate()` para que seja gerado o objeto do tipo Date() com os valores corretos em milissegundos, sem a necessidade de utilização de outras classes como a `Gregorian Calendar` (que é usada internamente), deixando a linha mais limpa:  
`Date data = EasyDate.toDate(dia, mes, ano);`  

[EasyDate]: https://github.com/PrintFSolutions/Educake/blob/master/src/main/java/io/github/printf/educake/controller/EasyDate.java
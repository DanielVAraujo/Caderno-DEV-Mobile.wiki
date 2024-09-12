# Tutorial 2 de Kotlin



## Como Fazer Um Robô Te Responder Por Kotlin


1. Vá para Replit e crie uma conta ou faça login.

2. Na Barra de pesquisa do Replit, pesquise "Kotlin" ou use um arquivo de Kotlin que você já utilizou antes

3. Cole o código no editor que aparece, substitua qualquer código existente pelo seguinte código Kotlin:
```
fun main() {
  println("Olá, Qual Seu Nome?")
  var nome: String = readLine()!!
  println("Seja Bem Vindo")
  println(nome)
  println("Qual Sua Idade?")
  var idade: String = readLine()!!
  var idadeint: Int = 0
  idadeint = idade.toInt()
  println("Sua Idade É:")
  println(idade)
}
```
Execute o código e clique no botão "Run" no canto superior direito para executar o código.
Você verá a saída e poderá interagir com o programa no console à direita.
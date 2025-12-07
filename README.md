# COFRINHO-DE-MOEDAS---JAVA
 Implementação um pequeno sistema que emula um "Cofrinho de moedas" em Java com um menu em que é oferecido ao usuário:  Adicionar moedas de diferentes valores e países em seu cofrinho  Remover moedas específicas do cofrinho.  Listar todas as moedas que estão dentro do cofrinho  Calcular quanto dinheiro existe no cofrinho convertido para Real.

//CLASSE PRINCIPAL
// Criação do objeto Cofrinho
     Cofrinho cofrinho = new Cofrinho();

     int opcao;

     do {
         // Menu do sistema
         System.out.println("\n==== COFRINHO ====");
         System.out.println("1 - Adicionar moeda");
         System.out.println("2 - Remover moeda");
         System.out.println("3 - Listar moedas");
         System.out.println("4 - Total convertido para Real");
         System.out.println("0 - Sair");
         System.out.print("Escolha uma opção: ");
         opcao = sc.nextInt();

         switch (opcao) {
             case 1:
                 // Menu para escolher o tipo de moeda
                 System.out.println("Escolha o tipo:");
                 System.out.println("1 - Real");
                 System.out.println("2 - Dólar");
                 System.out.println("3 - Euro");
                 int tipo = sc.nextInt();

                 // Leitura do valor
                 System.out.print("Digite o valor: ");
                 double valor = sc.nextDouble();

                 // Criação do objeto conforme tipo escolhido
                 if (tipo == 1) {
                     cofrinho.adicionar(new Real(valor));
                 } else if (tipo == 2) {
                     cofrinho.adicionar(new Dolar(valor));
                 } else if (tipo == 3) {
                     cofrinho.adicionar(new Euro(valor));
                 } else {
                     System.out.println("Tipo inválido!");
                 }
                 break;

             case 2:
                 // Remoção pelo índice
                 System.out.print("Digite o índice da moeda: ");
                 int indice = sc.nextInt();
                 cofrinho.remover(indice);
                 break;

             case 3:
                 // Listagem das moedas
                 cofrinho.listar();
                 break;

             case 4:
                 // Mostra o total convertido
                 System.out.println("Total em reais: R$ " + cofrinho.totalConvertido());
                 break;

             case 0:
                 System.out.println("Saindo...");
                 break;

             default:
                 System.out.println("Opção inválida!");
         }

     } while (opcao != 0);

     sc.close();
 }
}



//CLASSE ABSTRATA: MOEDA
package cofrinho;

//Classe abstrata Moeda
//Essa é a classe "mãe" de todas as moedas (Real, Dolar, Euro)
//Ela define o que toda moeda precisa ter e fazer

public abstract class Moeda {
 
 // Atributo que guarda o valor da moeda
 protected double valor;

 // Construtor da classe Moeda
 // Recebe o valor e guarda no atributo
 public Moeda(double valor) {
     this.valor = valor;
 }

 // Método que retorna o valor da moeda
 public double getValor() {
     return valor;
 }

 // Método abstrato que será implementado nas classes filhas
 // Ele converte o valor da moeda para Real (R$)
 public abstract double converterParaReal();

 // Método abstrato para exibir informações da moeda
 public abstract void info();
}



//CLASSE COFRINHO
package cofrinho;

import java.util.ArrayList;

//Classe Cofrinho
//Responsável por armazenar as moedas e realizar as operações

public class Cofrinho {

 // Lista que guarda todas as moedas adicionadas
 private ArrayList<Moeda> moedas = new ArrayList<>();

 // Método para adicionar uma moeda no cofrinho
 public void adicionar(Moeda moeda) {
     moedas.add(moeda);
     System.out.println("Moeda adicionada com sucesso!");
 }

 // Método para listar todas as moedas do cofrinho
 public void listar() {
     if (moedas.isEmpty()) {
         System.out.println("Cofrinho está vazio.");
     } else {
         // Percorre a lista e mostra cada moeda
         for (Moeda m : moedas) {
             m.info();
         }
     }
 }

 // Método para remover uma moeda pelo índice
 public void remover(int indice) {
     if (indice >= 0 && indice < moedas.size()) {
         moedas.remove(indice);
         System.out.println("Moeda removida com sucesso!");
     } else {
         System.out.println("Índice inválido!");
     }
 }

 // Método que soma todas as moedas convertidas para real
 public double totalConvertido() {
     double total = 0;

     // Percorre as moedas e soma em real
     for (Moeda m : moedas) {
         total += m.converterParaReal();
     }

     return total;
 }
}



//CLASSE REAL
package cofrinho;

//Classe Real
//Representa moedas que já estão em reais (R$)

public class Real extends Moeda {

 // Construtor que chama o construtor da classe mãe (Moeda)
 public Real(double valor) {
     super(valor);
 }

 // Como já está em real, não precisa converter
 @Override
 public double converterParaReal() {
     return valor;
 }

 // Exibe o tipo da moeda e seu valor
 @Override
 public void info() {
     System.out.println("Moeda: Real - Valor: R$ " + valor);
 }
}



//CLASSE DOLAR
package cofrinho;

//Classe Dolar
//Representa moedas em dólar

public class Dolar extends Moeda {

 // Construtor chamando a classe mãe
 public Dolar(double valor) {
     super(valor);
 }

 // Converte dólar para real usando uma taxa fixa (exemplo: 1 USD = 5.00 BRL)
 @Override
 public double converterParaReal() {
     return valor * 5.0;
 }

 // Exibe os dados da moeda
 @Override
 public void info() {
     System.out.println("Moeda: Dólar - Valor: US$ " + valor);
 }
}



//CLASSE EURO
package cofrinho;

//Classe Euro
//Representa moedas em euro

public class Euro extends Moeda {

 // Construtor chamando a superclasse
 public Euro(double valor) {
     super(valor);
 }

 // Converte euro para real usando taxa fixa (exemplo: 1 EUR = 5.50 BRL)
 @Override
 public double converterParaReal() {
     return valor * 5.5;
 }

 // Mostra as informações da moeda
 @Override
 public void info() {
     System.out.println("Moeda: Euro - Valor: € " + valor);
 }
}



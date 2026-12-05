# ListaDeExerc-cios7
1.
Na hierarquia de exceções em Java, tudo parte da classe java.lang.Throwable, que representa qualquer coisa que pode ser lançada e capturada em tempo de execução. Abaixo dela ramificam-se Exception e Error, e abaixo de Exception fica RuntimeException.
 * Throwable: É a superclasse de todos os erros e exceções no Java. Apenas objetos dessa classe (ou de suas subclasses) podem ser lançados com throw ou capturados com catch.
 * Exception: Representa condições excepcionais que uma aplicação pode querer tratar. As subclasses de Exception que não herdam de RuntimeException são as checked exceptions (exceções verificadas), exigindo tratamento explícito com try-catch ou declaração com throws na assinatura do método.
 * RuntimeException: É uma subclasse de Exception que representa as unchecked exceptions (exceções não verificadas). Costumam indicar erros de lógica ou uso incorreto da API (como NullPointerException ou ArrayIndexOutOfBoundsException) e não obrigam tratamento explícito em tempo de compilação.
 * Error: Indica problemas graves da JVM ou do ambiente (como OutOfMemoryError ou StackOverflowError). Normalmente a aplicação não deve tentar recuperar-se deles, pois geralmente são irrecuperáveis no fluxo normal do programa.
2.
O bloco try-with-resources é uma estrutura do Java (introduzida no Java 7) que declara recursos no cabeçalho do try e garante que eles sejam fechados automaticamente ao final do bloco, seja por execução normal ou por ocorrência de exceção, evitando vazamento de recursos e blocos finally verbosos.
Deve ser usado sempre que você abrir algum recurso que precise ser fechado ou liberado após o uso, como streams de arquivo, conexões de rede, conexões com banco de dados ou Scanner.
São compatíveis as classes que implementam a interface java.lang.AutoCloseable (e a java.io.Closeable, que estende AutoCloseable).

3.
O multi-catch permite capturar mais de um tipo de exceção em um único bloco catch, separando os tipos com o operador pipe (|), como em catch (IOException | SQLException e). Isso evita duplicação de código quando diferentes exceções exigem o mesmo tratamento.
O principal cuidado é que a variável da exceção capturada (por exemplo, e) é implicitamente final dentro do bloco, então você não pode reatribuir outro valor a ela; além disso, os tipos listados não podem ter relação de herança direta entre si (por exemplo, não faz sentido colocar Exception | IOException porque IOException já é filha de Exception).

4.
 * Leitura dos 5 números e armazenamento em um array de tamanho 5
 * Leitura do índice desejado pelo usuário e acesso ao elemento
 * Tratamento de ArrayIndexOutOfBoundsException caso o índice seja inválido
```java
import java.util.Scanner;

public class AcessoArray {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int[] numeros = new int[5];

        for (int i = 0; i < numeros.length; i++) {
            System.out.print("Digite o " + (i + 1) + "º número: ");
            numeros[i] = scanner.nextInt();
        }

        System.out.print("Digite o índice que deseja acessar (0 a 4): ");
        int indice = scanner.nextInt();

        try {
            System.out.println("Valor no índice " + indice + ": " + numeros[indice]);
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Índice inválido! Informe um valor entre 0 e 4.");
        } finally {
            scanner.close();
        }
    }
}
```
5.
 * Criação da exceção personalizada IdadeInvalidaException
 * Criação da classe Pessoa que valida a idade no intervalo de 0 a 150 e lança a exceção fora desse intervalo
```java
public class IdadeInvalidaException extends Exception {
    public IdadeInvalidaException(String mensagem) {
        super(mensagem);
    }
}

public class Pessoa {
    private int idade;

    public Pessoa(int idade) throws IdadeInvalidaException {
        setIdade(idade);
    }

    public void setIdade(int idade) throws IdadeInvalidaException {
        if (idade < 0 || idade > 150) {
            throw new IdadeInvalidaException("Idade inválida: " + idade + ". Deve estar entre 0 e 150.");
        }
        this.idade = idade;
    }

    public int getIdade() {
        return idade;
    }
}
```
6.
 * Captura da exceção original e relançamento de uma nova exceção passando a original como cause
 * Recuperação e exibição da causa usando getCause()
```java
public class RelancarExcecao {
    public static void processarNumero(String texto) throws Exception {
        try {
            int valor = Integer.parseInt(texto);
            int resultado = 100 / valor;
            System.out.println("Resultado: " + resultado);
        } catch (NumberFormatException | ArithmeticException e) {
            throw new Exception("Falha ao processar o número informado.", e);
        }
    }

    public static void main(String[] args) {
        try {
            processarNumero("abc");
        } catch (Exception ex) {
            System.out.println("Exceção capturada: " + ex.getMessage());
            Throwable causa = ex.getCause();
            if (causa != null) {
                System.out.println("Causa original: " + causa.getClass().getName() + " - " + causa.getMessage());
            }
        }
    }
}
```

# Threads e Sincronização em Java

Dois exemplos sobre threads em Java: um mostra uma **condição de corrida** e o outro mantém uma **interface gráfica responsiva** durante uma tarefa demorada.

## Contador

Três threads incrementam o mesmo contador 100 vezes cada. O valor esperado é 300, mas o resultado costuma ser menor, porque as threads leem e gravam o valor ao mesmo tempo e parte dos incrementos se perde.

Para corrigir, adicione `synchronized` ao método `incrementar`, em `Contador.java`:

```java
public synchronized void incrementar(int pos) {
```

Com isso, só uma thread por vez executa o método, e o resultado passa a ser 300.

## LabThreadsSwing

Janela em Swing que simula uma busca de 5 segundos em um banco de dados. A busca roda em uma thread separada, então o botão **Testar Interface** continua respondendo enquanto ela acontece.

## Como executar

Pré-requisito: JDK 8 ou superior.

```bash
git clone https://github.com/gus7avoh/trabalho-syncronized.git
cd trabalho-syncronized
```

Contador:

```bash
cd Contador
javac -d bin src/*.java
java -cp bin Main
```

LabThreadsSwing, a partir da raiz:

```bash
cd LabThreadsSwing
javac -d out src/com/appcadastro/labthreadsswing/*.java
java -cp out com.appcadastro.labthreadsswing.LabThreadsSwing
```

## Autor

**Gustavo Henrique Alves Maciel** · [GitHub](https://github.com/gus7avoh) · [LinkedIn](https://www.linkedin.com/in/gustavoham/)

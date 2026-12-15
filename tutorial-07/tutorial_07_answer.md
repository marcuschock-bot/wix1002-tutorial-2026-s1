# Tutorial 07 — Answers

### Question 1a
```java
Random rand = new Random();
PrintWriter out = new PrintWriter(new FileOutputStream("integer.txt"));

for (int i = 0; i < 10; i++) {
    out.println(rand.nextInt(1001));
}
out.close();
```

### Question 1b
```java
Scanner in = new Scanner(new FileInputStream("integer.txt"));
int largest = 0;

while (in.hasNextInt()) {
    int num = in.nextInt();
    System.out.println(num);

    if (num > largest) {
        largest = num;
    }
}

in.close();
System.out.println("Largest integer: " + largest);
```

### Question 1c
```java
Random rand = new Random();
ObjectOutputStream out = new ObjectOutputStream(
    new FileOutputStream("integer.dat"));

for (int i = 0; i < 10; i++) {
    out.writeInt(rand.nextInt(1001));
}
out.close();
```

### Question 1d
```java
ObjectInputStream in = new ObjectInputStream(
    new FileInputStream("integer.dat"));

int sum = 0;

for (int i = 0; i < 10; i++) {
    int num = in.readInt();
    System.out.println(num);
    sum += num;
}

in.close();
System.out.println("Average: " + sum / 10.0);
```

### Question 2a
```java
PrintWriter out = new PrintWriter(
    new FileOutputStream("d:\\data\\matrix.txt"));
```

### Question 2b
No error.

```java
try {
    PrintWriter out = new PrintWriter(new FileOutputStream("data.txt"));
    out.close();
} catch (FileNotFoundException e) {
    System.out.println("Problem with file output");
}
```

### Question 2c
```java
int num;
ObjectInputStream a = new ObjectInputStream(
    new FileInputStream("data.dat"));

num = a.readInt();
a.close();
```

### Question 2d
```java
ObjectOutputStream o = new ObjectOutputStream(
    new FileOutputStream("data.dat"));

o.writeChar('A');
o.close();
```

### Question 3
```java
import java.util.*;
import java.io.*;

public class Q3 {
    public static void main(String[] args) throws IOException {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter a sentence: ");
        String sentence = sc.nextLine();

        PrintWriter out = new PrintWriter(
            new FileOutputStream("data.txt"));

        for (int i = 0; i < sentence.length(); i++) {
            int ascii = sentence.charAt(i);
            String binary = Integer.toBinaryString(ascii);

            while (binary.length() < 8) {
                binary = "0" + binary;
            }

            out.println(binary);
        }
        out.close();

        Scanner in = new Scanner(new FileInputStream("data.txt"));

        while (in.hasNext()) {
            String binary = in.next();
            int ascii = Integer.parseInt(binary, 2);
            System.out.print((char) ascii);
        }

        in.close();
        sc.close();
    }
}
```
Todo comenzó por ser reacio de ocupar IDEs. No ocupar un IDE para desarrollar 
en Java puede parecer un suicidio y contraproducente pero me gusta saber en 
todo momento qué es lo que está haciendo el compilador y tener el control 
absoluto del proyecto que estoy desarrollando.

La segunda razón es mi obsesión con el proceso de desarrollo TDD (Test Driven 
Development) debido a los grandes beneficios que este proceso me aporta.  Es 
por esto que investigué sobre herramientas que me permitieran hacer todo el 
proceso más fácil y no tener que hacer todo manualmente.

Esta Wiki será parte de un tutorial de "programando Java con TDD" en un futuro 
no muy lejano. Aún es trabajo en proceso.

### Gradle

Gradle es una herramienta de automatización de compilación para varios 
lenguajes de programación. 

Se integra súper bien con varios IDEs, pero la razón de por qué lo elegí es por 
que se configura usando Groovy en vez de XML (como lo hace Maven) y porque se 
puede usar fácilmente desde la línea de comandos. Lo único que tengo que hacer 
para correr los test en Gradle es agregar la dependencia de JUnit, incluir un 
Plugin para mostrar algunos detalles de los tests (opcional) y ejecutarlos con 
el comando

```
./gradlew test
```

### Tests

[Todos los tests][tests] que escribí para el Certamen 1 fueron de caja negra, 
es decir se testeó que el comportamiento de los métodos sea el esperado con las 
entradas dadas.

[tests]: https://github.com/Bangaa/fantastic-train/blob/master/app/src/test/java/Certamen1/IanMejiasTest.java

Ejm 1: Test que comprueba que el método `parseData` parsee los datos 
correctamente.

```java
@Test
void testParseData() {
    String data = "ejemplo@gmail.com Ian Mejias Conejeros 12345678-9 +56987654321";
    String[] expected = new String[] {
        "ejemplo@gmail.com",
        "Ian Mejias Conejeros",
        "12345678-9",
        "+56987654321"
    };

    String[] actual = parseData(data);

    assertArrayEquals(expected, actual);
}
```

Ejm 2: Se testea la funcion `quedanEntradas`. Se espera que devuelva `True` o 
`False` correctamente cuando corresponda.

```java
@Test
void testAunHayEntradas() {
    int[] stock = {3,1,4,5};
    int[] ventas = {3,1,3,0};

    assertTrue(quedanEntradas(stock, ventas));
}

@Test
void testNoQuedanEntradas() {
    int[] stock = {3,1,4,5};
    int[] ventas = {3,1,4,5};

    assertFalse(quedanEntradas(stock, ventas));
}
```

La gracia de Gradle es que no testea código si no es necesario. Si el código 
fuente no ha sido cambiado desde la última vez que fue testeado, no lo testea 
de nuevo hasta que no se haya cambiado.

### Lo mejor

No es necesario instalar Gradle previamente para que todo esto funcione. En los 
archivos incluidos en el repositorio se incluyen scripts tanto para Linux como 
para Windows que instalan localmente la versión de Gradle que corresponde y 
ejecutan las tareas necesarias.

Como funciona muy bien con la línea de comandos, se puede instalar en un 
servidor de integración continua para que mezcle los cambios automáticamente a 
medida que las nuevas funcionalidades pases todas las pruebas.

# 1.Consultar a nivel de conceptos y ejemplos el uso de Interfaces en Java.


# 1.1. Qué es una interface en Java
Una interfaz () es sintácticamente similar a una clase abstracta, en la que puede especificar uno o más métodos que no tienen cuerpo ({}). Esos métodos deben ser implementados por una clase para que se definan sus acciones.

Por lo tanto, una interfaz especifica qué se debe hacer, pero no cómo hacerlo. Una vez que se define una interfaz, cualquier cantidad de clases puede implementarla. Además, una clase puede implementar cualquier cantidad de interfaces.

Para implementar una interfaz, una clase debe proporcionar cuerpos (implementaciones) para los métodos descritos por la interfaz. Cada clase es libre de determinar los detalles de su propia implementación. Dos clases pueden implementar la misma interfaz de diferentes maneras, pero cada clase aún admite el mismo conjunto de métodos. Por lo tanto, el código que tiene conocimiento de la interfaz puede usar objetos de cualquier clase, ya que la interfaz con esos objetos es la misma.

# ## 1.2. interface en el nuevo JDK:
Antes de continuar, se necesita hacer un punto importante. JDK 8 agregó una función a interface que hizo un cambio significativo en sus capacidades. Antes de JDK 8, una interfaz no podía definir ninguna implementación de ningún tipo. Por lo tanto, antes de JDK 8, una interfaz podría definir solo el qué, pero no el cómo, como se acaba de describir. JDK 8 cambió esto.

Hoy, es posible agregar una implementación predeterminada a un método de interfaz. Además, ahora se admiten los métodos de interfaz estática y, a partir de JDK 9, una interfaz también puede incluir métodos privados. Por lo tanto, ahora es posible que la interfaz especifique algún comportamiento.

Sin embargo, tales métodos constituyen lo que son, en esencia, características de uso especial, y la intención original detrás de la interfaz aún permanece. Por lo tanto, como regla general, con frecuencia creará y utilizará interfaces en las que no se utilizarán estas nuevas funciones. Por esta razón, comenzaremos discutiendo la interfaz en su forma tradicional. Las nuevas funciones de la interfaz se describen más adelante.
Aquí hay una forma general simplificada de una interfaz tradicional:

acceso interface nombre {
tipo-retorno metodo-nombre1(lista-parametros);
tipo-retorno metodo-nombre2(lista-parametros);
tipo var1 = valor;
tipo var2 = valor;
// ...
tipo-retorno metodo-nombreN(lista-parametros);
tipo varN = valor;
}


# 2.Consultar a nivel de conceptos y ejemplos la implementación del principio de Interface segregation

# 2.1Que es?
El Principio de Segregación de Interfaces, también conocido como Principio de Separación de Interfaces, Interface Segregation Principle o ISP, es el cuarto de los principios SOLID de la programación orientada a objetos. Éste reza:

«Los objetos no deberían verse forzados a depender de interfaces que no utilizan»

Esto viene a decir que cuando creamos interfaces (protocolos) para definir comportamientos, los objetos que se conforman a ellos no deberían verse forzados a implementar métodos que no va a utilizar.

Pero ojo, porque la definición original no se refiere a los objetos que se conforman a la interfaz en sí, si no a aquellos que utilizan la interfaz. Lee el artículo hasta el final, ya que te lo explicaré con un par de ejemplos para que entiendas la diferencia a la perfección.
# 2.2Ejemplo:
Database:

protocol Database {
    func all() -> [Post]
    func post(with id: String) -> Post?
    func save(post: Post)
}
Ahora podría utilizar el objeto Database en el PostListViewController para mostrar una lista de artículos:

final class PostListViewController: UIViewController {
    private let database: Database

    init(database: Database) {
        self.database = database
        super.init(nibName: nil, bundle: nil)
    }

    ...
}
Suponiendo que la aplicación sobre el blog utiliza CoreData como motor de persistencia, lo único que tendríamos que hacer es que crear una implementación del protocolo Database que, por debajo, utilice CoreData e inyectar esta implementación en el PostListViewController a través de su método init.

# BIBLIOGRAFIAS:
https://javadesdecero.es/intermedio/interfaces-ejemplos/
https://alexandrefreire.com/principios-solid/segregacion-interfaces/




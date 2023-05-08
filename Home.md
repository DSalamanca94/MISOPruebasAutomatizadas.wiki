## ANÁLISIS DE HERRAMIENTAS PARA PRUEBAS AUTOMATIZADAS E2E

### Herramienta: Kraken
  <table>
    <thead>
      <tr>
        <th>Pros</th>
        <th>Contra</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Se maneja nativamente el patrón Given, When, Then, lo que permite interactuar más fácilmente con los interesados que no son técnicos.</td>
        <td>Las ejecuciones de las pruebas dependen mucho del tiempo de respuesta del entorno de pruebas, lo cual puede hacer que las pruebas se comporten como Flaky Test.</td>
      </tr>
      <tr>
        <td>El patrón de PageObjet se puede implementar mediante un archivo js.</td>
        <td>Se distribuyen las pruebas en dos archivos, el “.feature” y el de los steps.js.</td>
      </tr>
      <tr>
        <td>Dá información de los errores en screenshots y logs.</td>
        <td>No es posible ejecutar solamente una prueba dado su nombre, por lo que hay que estar moviendo los archivos .feature de carpeta.</td>
      </tr>
      <tr>
        <td>Permite probar en diferentes navegadores.</td>
        <td>No se permite ejecutar toda lo suite de pruebas en una ejecución.</td>
      </tr>
      <tr>
        <td>Mantenimiento de las pruebas en formato Given, When, Then más sencillo.</td>
        <td>La velocidad de ejecución de las pruebas es lenta.</td>
      </tr>
      <tr>
        <td>La herramienta es multiplataforma, permite la ejecución sobre web como móvil.</td>
        <td></td>
      </tr>
    </tbody>
  </table>


### Herramienta: Cypress
  <table>
    <thead>
      <tr>
        <th>Pros</th>
        <th>Contra</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Controla mejor los tiempos en la respuestas de carga de las ventanas, lo que permite tener pruebas más estables.</td>
        <td>No maneja nativamente el patrón Given, When, Then.</td>
      </tr>
      <tr>
        <td>Maneja nativamente el patrón PageObject.</td>
        <td>El código no es tan fácil de presentar con los stakeholders si estos no tienen conocimiento técnico en pruebas.</td>
      </tr>
      <tr>
        <td>Permite evaluar los resultados mediante videos.</td>
        <td>Necesita un buen nivel de conocimiento de Javascript para su uso por lo cual la curva de aprendizaje puede ser más prolongada.</td>
      </tr>
      <tr>
        <td>La velocidad de ejecución de las pruebas es rápida.</td>
        <td></td>
      </tr>
      <tr>
        <td>Da más información de donde puede estar los errores.</td>
        <td></td>
      </tr>
      <tr>
        <td>Tiene una interfaz gráfica que facilita la gestión las pruebas.</td>
        <td></td>
      </tr>
      <tr>
        <td>Permite probar en diferentes navegadores.</td>
        <td></td>
      </tr>
    </tbody>
  </table>
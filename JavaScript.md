# Overview

## Key concepts, best practices, and core skills

***

### Table of contents

-   [Primitive types](./JavaScript#primitive-types-1)

***

[Primitive types](./JavaScript#primitive-types)
<details>
  <summary>
    <h3><em>SHOW</em></h3>
  </summary>
  <br>

  Primitive types content.
  Are they data types? What is data?

  ***

  <details>
    <summary>
      <b>Number</b>
    </summary>

  Number subcontent

  ***

  <br>
  </details>

  <details>
    <summary>
      <b>String</b>
    </summary>

  String subcontent

  <details>
    <summary>
      <em>String template literals</em>
    </summary>

  -   Backticks are used for interpolation (embedding expressions within **template literals**):
      1.  **Performance Overhead**: Template literals (backticks) can be slightly slower because they allow for complex features like interpolation and multi-line strings — which the JavaScript engine needs to handle — even if those features aren't used.
      2.  **Security Risks**: Using template literals all the time increases the risk of accidentally introducing security vulnerabilities, such as injection attacks, when interpolating untrusted data directly without proper sanitization.

  <sub>In general, for simple strings without interpolation, using single or double quotes can be more efficient and straightforward.</sub>
  </details>

  ***

  <br>
  </details>

  <details>
    <summary>
      <b>Boolean</b>
    </summary>

  Boolean subcontent

  ***

  <br>
  </details>

  <details>
    <summary>
      <b>Null</b>
    </summary>

  `null` represents the intentional absence of a value and must be explicitly assigned to a variable.

  ***

  <br>
  </details>

  <details>
    <summary>
      <b>Undefined</b>
    </summary>

  `undefined` indicates a variable that has been declared but has not yet been assigned a value.

  ```
  let color;
  console.log(color); // undefined
  ```

  ***

  <br>
  </details>

  <details>
    <summary>
      <b>Symbol*</b>
    </summary>

  Symbol* subcontent

  ***

  <br>
  </details>

  <details>
    <summary>
      <b>BigInt*</b>
    </summary>

  BigInt* subcontent

  ***

  <br>
  </details>

  <sub>**NOTE***: *Symbol* and *BigInt* are <b>not</b> commonly used in everyday coding.</sub>

  <br>
</details>
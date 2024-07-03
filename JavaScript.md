# Overview

## Key concepts, best practices, and core skills

**JavaScript** is built around the concept of *object-orientation* and therefore **objects** are its <em>cornerstone</em>.<br>
[Objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
consist of key-value pairs (called *properties*) used to organize data and functions.


***

### Table of contents

-   [Primitive types](./JavaScript#primitive-types-1)

***


[Primitive types](./JavaScript#primitive-types)
<details>
  <summary>
    <h3><em>Show</em></h3>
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

  <sub>**NOTE***: In general, for simple strings without interpolation, using single or double quotes can be more efficient and straightforward.</sub>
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

  `null` represents the intentional absence of any value and must be explicitly assigned to a variable.

  ***

  <br>
  </details>

  <details>
    <summary>
      <b>Undefined</b>
    </summary>

  `undefined` represents the absence of a value or assignment.

  ```
  let color;
  console.log(color); // undefined
  ```

  <sub>**NOTE***: `undefined` is the most common primitive type indicating the absence of a value.</sub>

  ***

  <br>
  </details>

  <details>
    <summary>
      <b>Symbol*</b>
    </summary>

  A primitive data type in **JavaScript** used to create unique identifiers for object properties.

  ***

  <br>
  </details>

  <details>
    <summary>
      <b>BigInt*</b>
    </summary>

  A primitive data type in **JavaScript** for handling arbitrarily large integers.

  ***

  <br>
  </details>

  <sub>**NOTE***: *Symbol* and *BigInt* are <b>not</b> commonly used in everyday coding.</sub>

  <br>
</details>


[Objects](./JavaScript#objects)
<details>
  <summary>
    <h3><em>Objects</em></h3>
  </summary>
  <br>

  An **object** is a <em>data structure that contains properties</em>, each defined by a key-value pair (referred to as *properties*).<br>
  These properties define the object's structure and store its data.<br>
  Each key uniquely identifies a value within the object.

  ```
  let person = {
    firstName: "John",
    lastName: "Doe",
    age: 30,
    hobbies: ["reading", "gaming", "music"],
    address: {
      street: "123 Main St",
      city: "Anytown", country: "USA"
    },
    greet() {
      return `Hello, my name is ${this.firstName} ${this.lastName}.`;
    }
  };
  ```

  ***

  <details>
    <summary>
      <b>Collapsible Subtitle 1st Level</b> [1]
    </summary>

  Collapsible Subcontent 1st Level [1]

  <details>
    <summary>
      <em>Collapsible Subtitle 2nd Level</em> [2]
    </summary>

  Collapsible Subcontent 2nd Level [2]

  </details>

  <sub>Collapsible Subcontent 1st Level</sub> [1]

  ***

  <br>
  </details>

  <details>
    <summary>
      <b>Collapsible Subtitle 1st Level</b> [3]
    </summary>

  Collapsible Subcontent 1st Level [3]

  ***

  <br>
  </details>

  <details>
    <summary>
      <b>Collapsible Subtitle 1st Level</b> [4]
    </summary>

  Collapsible Subcontent 1st Level [4]

  ***

  <br>
  </details>

  <sub>Collapsible Content 1st Level</sub> [0]

  <br>
</details>
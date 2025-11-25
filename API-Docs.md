# Core
## Question file upload

<details>
 <summary><code>PUT</code> <code><b>/upload</b></code> <code>Takes in a supported file type in a supported format, then parses and saves questions from it</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | course_code|  required | String  | The code of the course to upload the questions to (CHEM 1AA3, COMPSCI 2C03, etc.)  |
> | course_year|  required | Integer | The year the course is offered in   |
> | course_semester|  required | String  | The semester the course is offered in: WINTER, SPRING, SUMMER, FALL, MULTI-TERM  |


##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `text/plain;charset=UTF-8`        | `{"message": "File uploaded successfully"}`                         |
> | `400`         | `application/json`                | `...`                                                               |

##### Example cURL

> ```sh
>  curl -X PUT-H "Content-Type: application/form-data"  http://localhost:8000/
> ```

</details>
```<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link
      rel="stylesheet"
      href="https://cdn.jsdelivr.net/npm/bootstrap@4.0.0/dist/css/bootstrap.min.css"
      integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm"
      crossorigin="anonymous"
    />

    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Roboto&display=swap"
      rel="stylesheet"
    />

    <style>
      body {
        font-family: "Roboto", sans-serif;
        padding: 8px;
      }

      h1 {
        text-align: center;
        margin-bottom: 24px;
      }

      .table-section-container {
        margin: 0px 4%;
      }

      td {
        text-align: center;
      }
    </style>

    <title>Ekstazi Matrix</title>
  </head>
  <body>
    <h1>Dependency Visualizer</h1>
    <div class="table-section-container">
      <h2>Lista de dependências</h2>

      <div class="table-responsive">
        <table class="table table-dark table-striped table-bordered">
          <thead>
            <tr>
              <th scope="col"> </th>
              <th scope="col">Teste 2</th>
              <th scope="col">Teste 3</th>
              <th scope="col">Teste 4</th>
              <th scope="col">Teste 5</th>
              <th scope="col">Teste 6</th>
              <th scope="col">Teste 7</th>
              <th scope="col">Teste 8</th>
              <th scope="col">Teste 9</th>
              <th scope="col">Teste 10</th>
              <th scope="col">Teste 11</th>
              <th scope="col">Teste 12</th>
              <th scope="col">Teste 13</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <th scope="row">Arquivo 1</th>
              <td>x</td>
              <td></td>
              <td>x</td>
              <td>x</td>
              <td></td>
              <td>x</td>
              <td>x</td>
              <td></td>
              <td>x</td>
              <td>x</td>
              <td></td>
              <td>x</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- <ul>
      {% for test_case in test_cases %}
      <li>{{ test_case }}</li>
      {% endfor %}
    </ul> -->
  </body>
</html>
```
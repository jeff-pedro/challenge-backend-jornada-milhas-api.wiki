# Destinations

**Descrição**

Este módulo gerencia os destinos, permitindo criar, listar, atualizar e deletar destinos, além de buscar informações detalhadas de um destino.

---

### POST `/destinations`

**Descrição:** Cria um novo destino.

* **Headers:**

  `Content-Type: application/json`

* **Body:**

  ```json
  {
    "name": "Nome do destino",
    "target": "Alvo do destino",
    "descriptiveText": "Descrição detalhada",
    "photos": ["photo1.jpg", "photo2.jpg"]
  }
  ```

* **Resposta:**

  * **Status:** 201 Created

  * **Body:**

    ```json
    {
      "data": {
        "id": "uuid",
        "name": "Nome do destino",
        "target": "Alvo do destino",
        "descriptiveText": "Descrição detalhada",
        "photos": ["photo1.jpg", "photo2.jpg"]
      }
    }
    ```

---

### GET `/destinations`

**Descrição:** Lista todos os destinos.

* **Query Params:**

  * **name (opcional):** Filtra destinos pelo nome.

* **Resposta:**
  
  * **Status:** 200 OK

  * **Body:**

    ```json
    {
      "data": [
        {
          "id": "uuid",
          "name": "Nome do destino",
          "target": "Alvo do destino",
          "descriptiveText": "Descrição detalhada",
          "photos": ["photo1.jpg", "photo2.jpg"]
        }
      ]
    }
    ```

---

### GET `/destinations/:id`

**Descrição:** Busca os detalhes de um destino específico pelo ID.

* **URL Params:**

  * **id:** UUID do destino.

* **Resposta:**

  * **Status:** 200 OK

  * **Body:**

    ```json
    {
      "data": {
        "id": "uuid",
        "name": "Nome do destino",
        "target": "Alvo do destino",
        "descriptiveText": "Descrição detalhada",
        "photos": ["photo1.jpg", "photo2.jpg"]
      }
    }
    ```

---

### PATCH `/destinations/:id`

**Descrição:** Atualiza um destino existente.

* **URL Params:**
  
  * **id:** UUID do destino.

* **Body:**

  ```json
  {
    "name": "Novo nome do destino"
  }
  ```

* **Resposta:**

  * **Status:** 200 OK

  * **Body:**
  
    ```json
    {
      "message": "Destination #uuid was updated"
    }
    ```

---

### DELETE `/destinations/:id`

**Descrição:** Remove um destino.

* **URL Params:**

  * **id:** UUID do destino.

* **Resposta:**

  * **Status:** 200 OK

  * **Body:**

  ```json
  {
    "message": "Destination #uuid was deleted"
  }
  ```
